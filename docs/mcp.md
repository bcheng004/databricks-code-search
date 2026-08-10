# MCP server: tools and client setup

The `code_search` Databricks App exposes the indexed corpus to agents as an MCP server over
streamable HTTP, with a zoekt-style query language. This document is the caller-facing
reference: the tool surface, the response-size contract, and how to bring the app up and
point a client at it. For the query grammar itself see the README's
[Query language](../README.md#query-language) section.

## Bringing up the MCP app

`make deploy` ships the app **definition** and migrates the schema, but does not start app
compute (see the README's [Deploy](../README.md#deploy) section). To activate the MCP app —
run its compute, apply its read-only grant, and run a first index — use the full pipeline:

```bash
make deploy-activate TARGET=dev PROFILE=<profile>   # scripts/deploy.sh full
```

For prod, the job run-as SP is mandatory:

```bash
JOB_RUN_AS_SP=<client-id> make deploy-prod
```

The full pipeline, in order:

1. **Validate** the bundle; for prod, assert `JOB_RUN_AS_SP` is non-empty.
2. **Deploy** resources — Lakebase project, UC catalog, secret scope, job, both app
   definitions. Compute is not started yet.
3. **Seed the GitHub secret** if it is missing and `GITHUB_TOKEN` is set; otherwise warn
   and continue.
4. **Migrate** the schema as the deploying identity, *without* grants.
5. **Activate the MCP app** via `bundle run`, then poll for `ACTIVE` (15s × 10).
6. **Apply grants — MCP app** — read-only for its app SP, write for the job SP on prod.
7. **Index** — always runs; a failure warns without aborting the deploy.
8. **Print the app URL**, the webui bring-up hint, and the reminder about the MCP app's
   OAuth app connection.

Steps 4 and 6 are split around step 5 deliberately: a service principal's Postgres role
does not exist until its app first activates, so granting before activation cannot work —
the grant pass runs after activation and retries (5 × 10s) to absorb role-visibility lag.

If step 5 never reaches `ACTIVE`, the script falls back to
`databricks apps deploy <app> --source-code-path`, re-runs `bundle run`, and re-probes. The
script calls this the first-activation fallback.

## MCP tools

| Tool | Parameters | Returns |
|---|---|---|
| `search_code` | `query`, `limit=200`, `branch=None`, `commit=None`, `cursor=None`, `max_bytes=None` | file-grouped line matches with byte ranges |
| `semantic_search` | `query`, `limit=50`, `branch=None`, `max_bytes=None` | ranked chunks with `rrf_score` |
| `list_repos` | `max_bytes=None` | indexed repos with per-branch last-indexed metadata |
| `get_file` | `repo`, `path`, `branch=None`, `start_line=1`, `max_bytes=None` | a page of file content, or `found: false` |
| `find_references` | `symbol`, `limit=200`, `branch=None`, `max_bytes=None` | ranked candidate reference (call) sites with enclosing symbols |
| `list_imports` | `repo=None`, `target=None`, `direction=imports`, `branch=None`, `limit=200`, `max_bytes=None` | import edge sites; `repo` required for `imports`, `target` required for `imported_by` |

Every tool returns a JSON string. `limit` is clamped server-side: a non-positive value
falls back to 200, and anything above 1000 is capped there.

### Response size limits

Every MCP tool response is capped at a byte-denominated budget — `CODE_SEARCH_MCP_MAX_RESPONSE_BYTES`,
default `100000` bytes (~25k tokens at a ~4 bytes/token heuristic; no tokenizer dependency —
the budget is enforced against the exact serialized JSON string sent over the wire). Every
tool also accepts a per-request `max_bytes`, which only clamps the server ceiling **down**,
never up. This is enforced entirely on the MCP surface (`app/main.py`); the web UI's REST API
and the underlying payload builders are unaffected.

An over-budget response is never a failed tool call: it is truncated to fit, tail-trimmed in
each tool's dominant list (or, for `get_file`, cut to the largest whole-line prefix that fits),
and flagged `truncated: true` / `truncation_reason: "token_budget"` (extending the existing
`byte_cap`/`row_cap`/`match_budget` reasons). `search_code` and `get_file` carry resume
handles so a byte-budget trim is still traversable:

- **`search_code`** now accepts `cursor` and always runs in pagination mode — page 1 omits
  `cursor` (or passes `null`), and every response carries `next_cursor` (`str | null`); pass
  the previous response's `next_cursor` back as `cursor` to resume. When byte-budget
  truncation drops tail files, `next_cursor` is synthesized to resume exactly after the last
  file kept, so a full traversal recovers every **content** match losslessly. At least one
  file is always kept and a `next_cursor` always synthesized as long as there was at least one
  file to begin with — a single file whose own serialized size alone exceeds `max_bytes` (e.g.
  one file with thousands of matches) is still returned alone, with that one response exceeding
  the budget, rather than coming back as an empty, unresumable dead end. A `sym:` query's
  definitions fold in on page 1 only, so a symbol match that lands in a byte-budget-truncated
  tail is lost from that traversal (flagged `truncated`, not silently dropped) — a continuation
  page never re-runs the symbol leg. A garbled/tampered `cursor` string never raises: it comes
  back as `{"cursor_invalid": true, "reason": "..."}` with the normal empty envelope.
- **`get_file`** now accepts `start_line` (1-based; values below 1 clamp to 1) and every
  response carries `next_start_line` (the next page's `start_line`, or `null` when the file's
  tail already fit). Content is split on `"\n"` — the same rule `search_code`'s match line
  numbers use — so paging from `start_line=1` and rejoining each page's `content` with `"\n"`
  reconstructs the file byte-exactly (CRLF and no-trailing-newline files included). A single
  line whose JSON-encoded size alone exceeds the budget is still returned alone, flagged, with
  that one response exceeding the budget — always making forward progress outranks strict
  enforcement for that degenerate (e.g. minified one-line file) case.

`list_repos`, `find_references`, `list_imports`, and `semantic_search` have no cursor
plumbing, so their truncation (tail-trimmed `repos`/`sites`/`results`) is lossy: re-run with a
smaller `limit` or a narrower query to see what was cut.

**Behavior change:** because `search_code` now always runs in pagination mode, a plain grep
row-cap fill reports `truncated: false` plus a non-null `next_cursor` (there is a next page,
not an error) instead of the previous `truncated: true` / `truncation_reason: "row_cap"`.
`truncated: true` / `truncation_reason: "token_budget"` is the new byte-budget signal, and a
match-budget trip still reports `truncation_reason: "match_budget"` as before.

`branch` behaves differently per tool because `search_code` takes zoekt grammar and
`semantic_search` takes natural language: on `search_code` it is sugar for appending
`branch:"<value>"` to the query string (quoted, so `/`, `.`, and spaces need no escaping
of their own); on `semantic_search` it threads straight to the SQL predicate, never into
the free-text query. Omitted on either, results scope to each repo's default branch. On
`get_file`, `branch` disambiguates when a path has more than one indexed content version
(divergent branches) and the response's `branch` field reports which one was resolved —
never the literal string `"HEAD"` unless that is genuinely the resolved branch (e.g. a
repo with no `default_branch` recorded).

Recoverable conditions come back as payload fields —
`query_parse_error`, `query_too_broad`, `truncated`, `regex_incompatible`, `regex_invalid`,
`no_content_atom`, `zero_width_only_atoms`, `commit_not_indexed`, `cursor_invalid` — rather
than errors, so an agent can react without a failed tool call. `regex_invalid` is distinct
from `regex_incompatible`: the latter means Python `regex` (not Postgres) rejected an
otherwise-valid pattern and only degrades highlighting; `regex_invalid` means Postgres
rejected the pattern outright and the query did not run. Pagination rides the same envelope as
`next_cursor`, and the semantic tool adds its own status fields (`semantic_enabled`,
`semantic_schema_missing`). See [Response size limits](#response-size-limits) for the
byte-budget truncation signal (`truncation_reason: "token_budget"`) and the resume handles
(`next_cursor`/`next_start_line`) that ship with it.

`semantic_search` is natural-language hybrid search (vector ANN + BM25 fused by reciprocal
rank). It is **on by default** — the `chunks` schema rides the core migration chain and
embeddings go through the workspace AI Gateway, so `make deploy` is the whole enablement
story. Each result carries the chunk's `start_line`/`end_line` (null for rows indexed
before line tracking). Opt out with `CODE_SEARCH_SEMANTIC_ENABLED=0` (on both apps and the
job); disabled, it returns `semantic_enabled: false` and touches neither the database nor
the embedder. The target Lakebase project's managed preload including
`lakebase_vector,lakebase_text` is a stated project assumption — see
[`runbooks/semantic-enablement.md`](runbooks/semantic-enablement.md).

`find_references` and `list_imports` serve the knowledge-graph reference edges. They are
**candidate-set, not compiler-precise** (grep-not-LSP): a call site is name-resolved to the
`symbols` definitions its callee name could plausibly mean, ranked (`same_repo`/`same_file`/
`kind_match`) but never collapsed to a single binding — `resolution` is `unique` (1
candidate), `ambiguous` (2+), or `unresolved` (0), and the true pre-cap `candidate_count`
survives capping. `list_imports` has two directions: `imports` enumerates a repo's import
sites (`repo` required) and `imported_by` finds who imports a given dotted `target`
corpus-wide (`target` required); invalid input comes back as a structured payload
(`unsupported_direction`/`missing_repo`/`missing_target` with a `reason`), never an error, and
import edges keep the full dotted path (so most read `unresolved` = external, by design).

**"What tests cover symbol X"** needs no dedicated tool: call `find_references(X)` and
client-side filter `sites` by your test-path convention (e.g. `file` starting with `tests/`);
each surviving site's `enclosing_symbol` names the covering test. Two follow-ups are
deliberately **deferred** past #87: repo/kind-scoped `find_references` filters, and per-file
forward imports ("what does file F import").

Two HTTP routes sit alongside the MCP mount: `GET /health` is liveness and never touches
the database, and `GET /ready` runs `SELECT 1 FROM repos LIMIT 1` so that a role holding
connect-but-not-select fails as 503 instead of shipping green.

## Connecting a client

The server speaks streamable HTTP at `https://<app-url>/mcp`. Every caller needs `CAN_USE`
on the app, whichever path below you take.

Get the URL — the `make deploy-activate` pipeline prints it at its final step, and afterwards:

```bash
databricks apps get <app-name> -o json | jq -r '.url'
```

Claude Code users can optionally install this repository's skill plugin after configuring the
server. The plugin adds tool-use guidance; it does not configure a server or change
authentication, so this table still applies.

There are two ways to authenticate. They differ in who has to do setup work, not in what the
agent sees:

| | [`uc-mcp-proxy`](#option-a-uc-mcp-proxy-recommended) | [Native OAuth](#option-b-native-oauth-app-connection) |
|---|---|---|
| Transport to the client | stdio (proxied) | streamable HTTP |
| Account-admin setup | none | app connection + redirect URLs |
| Credentials | your Databricks CLI profile | per-client OAuth client ID |
| Works in every MCP client | yes | only clients Databricks documents |

### Option A: `uc-mcp-proxy` (recommended)

[`uc-mcp-proxy`](https://github.com/IceRhymers/uc-mcp-proxy) is a stdio-to-streamable-HTTP
shim that attaches a Databricks OAuth bearer from your **existing CLI profile** — the same
trick `make smoke` uses. Because it never runs the MCP OAuth flow, it needs no app
connection and no redirect URLs, which skips prerequisite 2 entirely.

Authenticate the CLI once — same profile you used in the README's
[Quick start](../README.md#quick-start):

```bash
databricks auth login -p <profile> --host https://<workspace-host>
```

#### Claude Code: install the optional skill plugin

This repository is also a Claude Code plugin marketplace. Its plugin installs a skill with
cross-repository routing and tool-use best practices; it deliberately does **not** configure the
server or register an MCP server.

```bash
# Replace <your-org> with the org that owns your fork.
# (upstream: IceRhymers/databricks-code-search)
claude plugin marketplace add <your-org>/databricks-code-search
claude plugin install databricks-code-search@databricks-code-search
```

Both steps are also reachable as `/plugin` from inside a session. To run a local checkout
without adding a marketplace at all:

```bash
claude --plugin-dir ./claude-plugin
```

#### Any client: register the server manually

Add the server. Claude Code (without the plugin):

```bash
claude mcp add code-search -- uvx uc-mcp-proxy --url https://<app-url>/mcp
```

Any client that reads an `mcpServers` block — Claude Desktop, Cursor, Windsurf, VS Code —
takes the same command as JSON:

```json
{
  "mcpServers": {
    "code-search": {
      "type": "stdio",
      "command": "uvx",
      "args": ["uc-mcp-proxy", "--url", "https://<app-url>/mcp"]
    }
  }
}
```

`uvx` fetches the proxy on demand, so there is nothing to install; `uv tool install
uc-mcp-proxy` pins it locally if you would rather not pay the fetch on every launch.

Useful flags:

- `--profile <name>` — pick a non-default CLI profile. Worth setting explicitly if you have
  several workspaces configured, since the default profile is easy to lose track of.
- `--auth-type databricks-cli` — force CLI-profile auth when ambient
  `DATABRICKS_*` environment variables would otherwise be picked up first.
- `--no-auto-login` — for CI and headless runs. On an OAuth U2M profile with an expired
  token the proxy otherwise shells out to `databricks auth login` and opens a browser,
  which hangs a non-interactive job. Supply `DATABRICKS_TOKEN` (or M2M client
  credentials) instead.

Multi-workspace users pick a profile here with `--profile`, or by exporting
`DATABRICKS_CONFIG_PROFILE`. Use `--auth-type databricks-cli` when ambient `DATABRICKS_*`
environment variables would otherwise be picked up first.

Note that auto-login fires **only** for OAuth (`databricks-cli`) profiles. On PAT, M2M, or
Azure profiles the proxy reports the failure rather than re-running login, so it cannot
overwrite credentials you did not ask it to touch.

Registering the server is all it takes to deliver its guidance to the client: the MCP
`initialize` handshake delivers the server's `instructions` to the client automatically, with
no per-client or per-repo configuration needed. Any MCP client speaking the protocol receives
it — Claude Code, Cursor, Windsurf, VS Code — not just the one shown above. What a client then
does with it is client behavior, not something the protocol guarantees. The optional plugin adds
request-text-triggered routing and best practices for Claude Code after manual setup; every
client still receives the server instructions without it.

### Option B: native OAuth app connection

Use this if you want the client to hold its own OAuth registration rather than ride on your
CLI profile. It requires prerequisite 2 to be done first: an account admin registers an app
connection (Account Console → **Settings → App Connections**) carrying the client's redirect
URL and either `all-apis` or a narrower scope set. The CLI equivalent:

```bash
databricks account custom-app-integration create --json '{
  "name": "code-search-mcp",
  "redirect_urls": ["http://localhost:8080/oauth/callback"],
  "confidential": false,
  "scopes": ["all-apis"]
}'
```

That returns the client ID the client below needs. Claude Code:

```bash
claude mcp add-json code-search \
  '{"type":"http","url":"https://<app-url>/mcp","oauth":{"clientId":"<client-id>","callbackPort":8080}}'
```

The `callbackPort` must match the port in the registered redirect URL, or the browser
round-trip dead-ends after consent.

Machine-to-machine callers skip the redirect entirely and authenticate with
`DATABRICKS_CLIENT_ID` / `DATABRICKS_CLIENT_SECRET` on a service principal holding
`CAN_USE`.

Two limits are worth knowing before you commit to this path. Databricks does not support
**dynamic client registration**, so clients that only speak DCR cannot use OAuth against
this endpoint at all — those need Option A. And **PAT auth does not work here**: Databricks
supports bearer-token auth for managed MCP servers, but Apps-hosted servers like this one are
OAuth-only, so an `Authorization: Bearer <pat>` header gets you the login redirect, not JSON.

### Troubleshooting

**A 302 where you expected JSON** means the request was unauthenticated. Under Option A,
your CLI token is missing or expired — re-run `databricks auth login`. Under Option B, it is
the classic symptom of a missing or misconfigured app connection.

**403 after a successful login** is authorization, not authentication: the identity reached
the app but lacks `CAN_USE`. Grant it in the app's permissions.

**Tools list, but every search returns nothing.** The corpus is empty rather than the
connection broken — check with `make smoke TARGET=dev ARGS=--expect-indexed`, and see the
README's [Configuring what gets indexed](../README.md#configuring-what-gets-indexed).

**The `code-search` tools are missing after installing the plugin.** The plugin installs only
an optional skill; it never registers an MCP server. Confirm the client has a manually configured
`code-search` server with `/mcp` or `claude mcp list`, then follow the Option A or Option B setup
above. Until the server is connected, the skill can only use workspace-local tools.

**The skill never fires.** The skill is optional and the server's own instructions still route
requests without it, so an absent skill is not a broken install. Confirm the part that matters
— that the server is connected — with `/mcp`.
