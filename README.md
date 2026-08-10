# databricks-code-search

An agent-facing code search service on Databricks: a scheduled job indexes GitHub
repositories into Lakebase Postgres, and an MCP server exposes that corpus to agents
over streamable HTTP with a zoekt-style query language.

It exists so an agent can grep a codebase it has never cloned. The corpus is shared and
read-only at query time; there is no per-user filtering, so only index repositories every
caller of the MCP endpoint is allowed to read.

## Quick start

**1. Clone and install.** Needs Python 3.12+ and [uv](https://docs.astral.sh/uv/).

```bash
git clone git@github.com:IceRhymers/databricks-code-search.git && cd databricks-code-search
make install
```

**2. Authenticate the Databricks CLI.** Interactive browser flow. The profile name you use
here is the one you pass to every `make` command as `PROFILE=<name>`:

```bash
databricks auth login -p <profile> --host https://<workspace-host>
databricks auth describe -p <profile>   # confirm it resolved to the right workspace
```

The Makefile defaults to `PROFILE=DEFAULT` and exports it as `DATABRICKS_CONFIG_PROFILE`,
so if you logged in under any other name you must pass `PROFILE=<name>` — otherwise every
command silently targets the wrong workspace (or an unauthenticated one).

**3. Export the GitHub token.** A token that can read the repos you intend to index.
`make deploy` seeds it into the bundle's secret scope for you:

```bash
export GITHUB_TOKEN=ghp_...
```

Without it the deploy still succeeds and the app still serves, but indexing has no
credential and the corpus stays empty. You can add it later with `make set-secrets`.

**4. Pick what to index, then deploy.**

```bash
$EDITOR config.yaml                      # the template ships with nothing selected
make deploy TARGET=dev PROFILE=<profile> # deploy definitions, migrate schema, run indexing job once
```

With `config.yaml` unedited the indexer fails fast (`connection selects nothing`) and the
corpus stays empty — uncomment `users:`/`orgs:`/`repos:` and fill in your own first. See
[Configuring what gets indexed](#configuring-what-gets-indexed).

> [!IMPORTANT]
> **Expect the first `make deploy` on a brand-new Lakebase project to FAIL**, at the
> migrate step, with:
>
> ```
> lakebase_vector must be loaded via shared_preload_libraries
> ```
>
> This is by design, not a misconfiguration — semantic search is default-on, and its DDL
> needs **Lakebase Search** enabled on the project first. The whole migration runs in one
> transaction, so it rolls back cleanly and leaves the database empty; there is nothing to
> undo before retrying.
>
> Enable it once, per project
> ([docs](https://docs.databricks.com/aws/en/oltp/projects/lakebase-search#enable-lakebase-search)):
>
> 1. Open your Lakebase project → **Settings** in the left nav.
> 2. Find the **Lakebase Search** section.
> 3. Click **Enable Lakebase Search**.
>
> Requires Postgres 16+, and beta access granted by your Databricks account representative.
> It **restarts all computes in the project** (dropping active connections) and **cannot be
> turned off once enabled**. Not settable via the bundle, the CLI, or the API.
>
> Then re-run `make deploy TARGET=dev PROFILE=<profile>` — it is idempotent and picks up
> where it left off. See [Manual prerequisites](#manual-prerequisites) item 4.

A few one-time pieces cannot be scripted — see [Manual prerequisites](#manual-prerequisites)
next. `make deploy` ships the resource definitions, migrates the schema, and runs the indexing
job once to populate the corpus — but it does **not** start any app compute. To activate the
MCP server app and connect a client, see [`docs/mcp.md`](docs/mcp.md).

## Manual prerequisites

Four things the bundle cannot create, and which mostly need a human (or an account
admin). The first three gate a working MCP endpoint (see [`docs/mcp.md`](docs/mcp.md)); the
fourth gates `make migrate`/`make deploy` (the core chain creates the semantic `chunks`
schema).

**1. Pre-created service principals.** An account admin creates the service principals
once; their client IDs become `app_sp_client_id` and `job_run_as_sp`. The bundle does not
create service principals. For prod, `make deploy-prod` refuses to run unless
`JOB_RUN_AS_SP=<client-id>` is set — that SP is declared as the `code-search-job-writer`
Postgres role and is what the indexing job runs as.

**2. Account-admin OAuth app connection.** MCP client auth on Databricks Apps is
**OAuth-only — there is no PAT path**. An account admin must register a Databricks OAuth
app connection (Account Console → Settings → App Connections) with the client's redirect
URLs, e.g. `http://localhost:<port>/oauth/callback` for Claude Code or Claude Desktop.
Until this exists, no external MCP client can reach `/mcp` over native OAuth — requests get
an OAuth redirect instead of a response.

This prerequisite is **avoidable**: the recommended client setup uses `uc-mcp-proxy`, which
borrows your Databricks CLI credentials instead of running the MCP OAuth flow, so it needs
no app connection and no redirect URLs. Only take on prerequisite 2 if you specifically want
native per-client OAuth. See [`docs/mcp.md`](docs/mcp.md).

`make smoke ARGS=--enable-mcp` is not blocked by this: it authenticates with your own
Databricks login (`WorkspaceClient().config.authenticate()`), so it needs `CAN_USE` on the
app but not the app connection. `deploy.sh`'s step-11 reminder says no client can reach
`/mcp` without the app connection; that holds for external MCP clients but not for
`make smoke`.

**3. GitHub token.** `make set-secrets` writes `GITHUB_TOKEN` into the bundle-created
secret scope (`code-search` / `github_token` by default). `make deploy` will do this for
you if `GITHUB_TOKEN` is exported; without it the deploy still succeeds and the app still
serves, but indexing has no credential and the corpus stays empty.

**4. Lakebase Search (gates `make migrate` / `make deploy`).** The Lakebase project's
Databricks-managed `shared_preload_libraries` must include `lakebase_vector,lakebase_text`
before the schema can be created. Semantic search is default-on and its DDL rides
`make migrate`, so **the first `make deploy` against a project without this fails** with
`lakebase_vector must be loaded via shared_preload_libraries`. That error is the intended
signal, and the failed migration rolls back in full — fix the prerequisite and re-run.

Enable it in the project's UI — **Settings → Lakebase Search → Enable Lakebase Search**
([docs](https://docs.databricks.com/aws/en/oltp/projects/lakebase-search#enable-lakebase-search)).
Requires Postgres 16+ and beta access from your Databricks account representative.
Enabling **restarts every compute in the project** and is **one-way — it cannot be turned
off**. It is not settable through the bundle, the CLI, or the API (attempting it returns
`setting cannot be changed`), and it is per-project: `dev` and `prod` share one project by
default, but a separate CI project needs its own. Verify with:

```sql
SHOW shared_preload_libraries;  -- must list lakebase_vector and lakebase_text
```

See [`docs/runbooks/semantic-enablement.md`](docs/runbooks/semantic-enablement.md) for the
full rationale and the opt-out path if you would rather not run semantic search at all.

## Setting this up with an agent

Setup splits cleanly between what a coding agent can do and what needs a human. If you
are an agent bootstrapping this project, do the following yourself:

1. Clone the repo and run `make install` (needs Python 3.12+ and `uv`).
2. Confirm the CLI is authenticated before anything that touches the workspace:
   `databricks auth describe -p <profile>`. If it errors, stop and ask your human to run
   `databricks auth login -p <profile>` — it is an interactive browser flow you cannot
   complete yourself.
3. Edit `config.yaml`: uncomment and fill `users:` / `orgs:` / `repos:` under
   `connections`. The file documents every knob inline.
4. Run `make lint && make test` to verify the checkout.
5. Deploy with `make deploy TARGET=dev PROFILE=<profile>`. Pass `PROFILE` on every `make`
   command unless the profile is literally named `DEFAULT`. **On a brand-new Lakebase
   project expect this to fail at the migrate step** with `lakebase_vector must be loaded
   via shared_preload_libraries` — do not try to work around it; ask your human to enable
   Lakebase Search (prerequisite 4), then re-run the same command.
6. `make deploy` runs the indexing job once as its last step, so a corpus is populated as
   long as the GitHub token is set (below) before you deploy. If you added the token after
   deploying, `export GITHUB_TOKEN=<token> && make set-secrets` then re-run `make index
   TARGET=dev` to populate it (no app activation needed — the job runs from the shipped
   definition).
7. `make deploy` starts no app compute. To serve the corpus, activate the MCP app with
   `make deploy-activate TARGET=dev` — see [`docs/mcp.md`](docs/mcp.md).
8. Verify with `make smoke TARGET=dev ARGS=--expect-indexed` (needs the app activated).

Ask your human for the pieces you cannot do yourself:

- **A GitHub token** that can read the repositories being indexed. The human only
  supplies the value; you write it into the secret scope with `make set-secrets`
  (scope `code-search`, key `github_token` by default).
- **Databricks CLI auth** — `databricks auth login -p <profile> --host
  https://<workspace-host>` is an interactive browser flow.
- **The account-admin prerequisites above** — service principals (always), the OAuth
  app connection (only for native MCP OAuth), and **Lakebase Search enablement**
  (prerequisite 4). The last one is a UI-only, irreversible, compute-restarting action a
  human must take; you cannot script it, and `make deploy` cannot succeed without it.

## Architecture

<img src="docs/diagrams/architecture.png" alt="GitHub to indexing job to Lakebase Postgres to MCP server to MCP client" width="450">

The job resolves each repo's default branch (plus any extra branches `config.yaml`
declares, see [Configuring what gets indexed](#configuring-what-gets-indexed)) to an
immutable SHA per branch, downloads the tarball for that SHA (no git binary — the job runs
on serverless), parses every source file, extracts symbols with tree-sitter, and writes
files and symbols in a single transaction per `(repo, branch)`, stamped with that SHA.
Content shared byte-for-byte across branches dedupes into one row carrying every branch
that resolves to it; a branch's stale membership is then swept from rows it no longer
resolves to, so a failure rolls back that `(repo, branch)` update whole rather than
leaving it half-applied (other repos and branches continue; the run still exits
non-zero).

The server holds one process-scoped SQLAlchemy engine over a 5-connection pool, minting a
fresh Lakebase OAuth token on each physical connection. Query work runs off the event loop
under a 5-token limiter sized to the pool.

The full deployment surface — one bundle carrying the job, the secret scope, and both
apps, each app reading through its own service principal's least-privilege grant, with
embeddings flowing through the workspace AI Gateway:

<img src="docs/diagrams/overall-architecture.png" alt="Overall architecture: config.yaml, GitHub, and the secret scope feed the indexing job, which writes to Lakebase Postgres and embeds chunks via the AI Gateway; the MCP server and web UI apps read Lakebase with read-only grants and serve an MCP agent over OAuth and a browser over CAN_USE respectively" width="700">

## Query language

`search_code` takes a zoekt-style query. Seven fields are supported:

| Field | Meaning | Example |
|---|---|---|
| `repo:` | repository name, always case-insensitive | `repo:acme` |
| `file:` | file path | `file:src/` |
| `lang:` | language, lowercased; unknown values match nothing | `lang:go` |
| `sym:` | symbol name (correlated `EXISTS` over `symbols`) | `sym:Handler` |
| `branch:` | exact branch-membership match (GIN-served `@>`, not a glob/regex) | `branch:main` |
| `commit:` | git hash (full SHA or ≥7-char hex prefix); scopes to the indexed branch heads at that commit | `commit:abc1234` |
| `case:` | `yes` or `no`; query-global, last one wins | `case:yes Foo` |

Values may be bare (`repo:acme`), quoted (`repo:"my repo"`), or regex
(`file:/foo\/bar/`). `repo:`, `file:`, and `sym:` values are treated as regex patterns and
are never escaped. `branch:` is the one exception — its value is matched **exactly**
against a file's real branch membership, never as a regex or glob, and diverges from
`repo:`'s `~*` semantics on purpose (see
[`docs/runbooks/multi-branch.md`](docs/runbooks/multi-branch.md#4-branch-query-semantics--exact-not-a-glob)).

Content terms are substrings (`foo`, or `"a b"` to keep spaces) or regexes (`/Foo.*Bar/`).
Matching is **case-insensitive by default** — there is no smart-case inference like zoekt's.

### Branch scoping

Without `branch:` (or the `branch` tool parameter below), results are scoped to **each
repo's default branch only** — a file present on a non-default branch never surfaces
unless a query explicitly asks for it. `branch:<name>` (or `branch=<name>` on
`search_code`/`semantic_search`/`get_file`) restricts to files whose indexed branches
include `<name>`, exactly. Which non-default branches are indexed at all is a
`config.yaml`-time decision (`branches:` globs, capped at 20 per repo) — see
[Configuring what gets indexed](#configuring-what-gets-indexed) and
[`docs/runbooks/multi-branch.md`](docs/runbooks/multi-branch.md) for the indexer/deploy
side of multi-branch support.

### Commit scoping

`commit:<hash>` resolves a git hash — a full 40-char SHA or a hex prefix of **≥7 chars**,
matched git-style against `repo_branches.last_indexed_commit` (never `files.commit`, which
is write-only and ambiguous under multi-branch dedup) — to the (repo, branch) heads indexed
at that commit. Non-hex or too-short/too-long values are a query error. It has **two moods**:

- **Reverse lookup** — a bare `commit:<hash>` returns a `resolved` list (each `repo`,
  `branch`, full `commit`, `index_time`) and an **empty** `files` list: which branch heads
  are indexed at that commit.
- **Scoped search** — `commit:<hash> <terms>` runs a normal search scoped to the resolved
  heads and returns both `files` and the same `resolved` list. Because a commit scope is a
  branch scope, it opts out of the implicit default-branch conjunct — a hash resolving to a
  non-default branch (e.g. `release-2.1`) searches that branch, not the default.

A hash that matches no indexed branch returns empty `files` with `commit_not_indexed: true`
(never a silent unfiltered search). A prefix that collides across several branches/repos
resolves to **all** of them and scopes to the union. Search results and `get_file` carry the
resolved head's `commit` when the scope resolves to a specific branch. The `commit` tool param
on `search_code` is sugar for appending the atom. **v1 is code (`search_code`) only** —
`semantic_search` does not support `commit:` (a `commit:` in a semantic query is treated as
plain text); use `branch` there.

Whitespace means AND, `OR` (any case) means OR, and AND binds tighter:

```
a b OR c d          ==  (a AND b) OR (c AND d)
(a OR b) (c OR d)   ==  parentheses override precedence
repo:acme lang:go /Foo.*Bar/
```

### Negation

A `-` prefixing a term or group **negates** it: `-foo` excludes files matching `foo`,
`-repo:acme` excludes the `acme` repo, `-/Foo/` excludes the regex, and `-(a b)` negates a
whole group. `-` applies to any field (`-branch:x`, `-lang:go`, …). It binds to the next
term only (tighter than the implicit AND), so `-a b` is `(NOT a) AND b`; double negation is
kept as written (`--foo` is `NOT NOT foo`, not simplified). A `-` is negation only when it
starts a term with something to negate right after it — a `-` at end of input, before a
space, or before `)` (e.g. `a - b`, `foo -`, `(a -)`) stays a literal, as do interior
dashes (`foo-bar`) and dashes inside field values.

Negation on nullable columns follows standard three-valued SQL: a row with NULL `content`
matches **neither** `content:foo` nor `-content:foo`. A negated `branch:`/`commit:` is an
*exclusion*, not a scope selection, so it does **not** opt the query out of default-branch
scoping — `-branch:x foo` still searches the default branch, just excluding `x`.

> **Compatibility break.** Before this, a leading `-foo` was a literal substring. A
> bookmarked or stored `-foo` query now means negation. To search for a literal leading
> dash, quote it: `"-foo"` parses as the substring `-foo`.

Negation is lexical-search only (`search_code` and the web UI's Search page); a leading `-`
is rejected in semantic search (`semantic_search` and the web UI's Semantic page) — remove it
or quote the term to search it as text.

Unsupported syntax. Most of these raise; the first is silent and therefore more dangerous:

- **`AND` as a keyword.** `a and b` silently searches for the literal word `and`.
- **`content:`**, and the single-letter aliases `r` `f` `l` `b` `c` `s` — reserved, and
  raise a parse error. (`branch:` is no longer reserved — see the field table above.)
- **Dangling `OR`** (`a OR`, `OR a`) and **empty groups** (`()`) raise.

### Regex is not RE2

Two different engines run in sequence, and neither is zoekt's RE2:

1. Postgres POSIX ARE (`~` / `~*`) selects which files match. An invalid pattern (any
   polarity) surfaces as the recoverable `regex_invalid` payload field carrying the
   Postgres message, not a parse error and not a failed tool call.
2. Python `regex` (a `re`-compatible superset, still not RE2) rescans those files to produce
   the highlighted line matches.

The practical consequences: `^` and `$` are line anchors and `.` never crosses lines;
a Postgres-valid pattern that Python `regex` rejects contributes no highlights *for that atom*
and sets `regex_incompatible`, so a single-atom query of that shape returns nothing while
other atoms in the same query still match; and case folding can disagree on non-ASCII pairs
(`ß`/`SS`, Turkish dotless `ı`). ASCII is unaffected.

Line matching is also **highlight-driven** — a file appears only if some line produces a
non-empty highlight. A content-free filter query like `lang:go` on its own, or a zero-width
pattern like `/^/`, returns nothing even though the SQL predicate matched. `sym:` is the
exception: `search_code` runs a separate symbol leg, so `sym:Handler` returns definitions
(carrying `symbols` and a `line`, but empty `text`) rather than falling into this hole.

Python-side matching is bounded by a per-request **match budget** (default 2000ms,
configurable via `CODE_SEARCH_MATCH_BUDGET_MS`) so a catastrophic-backtracking regex on a
single under-cap file cannot pin a worker: when the budget trips, scanning stops and the
result comes back with `truncated=True` and `truncation_reason="match_budget"`. This
complements `statement_timeout` (which bounds the database, not the rescan). The `regex`
module releases the GIL while matching, so a budgeted pathological scan does not block the
event loop.

## Deploy

`make deploy` (see [Quick start](#quick-start)) runs `scripts/deploy.sh deploy-only`, which
ships **all resource definitions**, migrates the schema, and runs the indexing job once. It
does **not** start any app compute. In order:

1. **Validate** the bundle; for prod, assert `JOB_RUN_AS_SP` is non-empty.
2. **Deploy** resources — Lakebase project, UC catalog, secret scope, job, both app
   definitions. App compute is not started.
3. **Seed the GitHub secret** if it is missing and `GITHUB_TOKEN` is set; otherwise warn
   and continue.
4. **Migrate** the schema as the deploying identity, *without* grants.
5. **Index** — run the indexing job once to populate the corpus. Non-fatal: a missing GitHub
   token (or, on prod, an ungranted job writer SP — see below) warns without aborting the
   deploy.

That is the whole of `make deploy`: definitions on the workspace, a migrated schema, and a
populated corpus — but no serving app. Bringing an app up (activation + grants) is a
separate, explicit step per app:

- **MCP server app** (`code_search`) — `make deploy-activate` runs the full
  `scripts/deploy.sh full` pipeline (steps 1–5 above, plus activate → grant the app SP).
  For prod, the job run-as SP is mandatory: `JOB_RUN_AS_SP=<client-id> make deploy-prod`.
  See [`docs/mcp.md`](docs/mcp.md) for the full step list and the first-activation fallback.
- **Web UI app** (`webui`) — its definition ships here too but is never activated by any
  pipeline. Bring it up with the opt-in steps in
  [`docs/runbooks/webui.md`](docs/runbooks/webui.md).

App SP grants are split out from `make deploy` deliberately: a service principal's Postgres
role does not exist until its app first activates, so a grant pass can only run after
activation — which is why it lives in the per-app bring-up. The **dev** indexing job needs no
such grant: it runs as the deploying developer, who owns the tables from the migrate step. On
**prod** the job runs as the job writer SP, whose grant rides app activation — so step 5 above
can warn on a fresh prod until `make deploy-prod`/`deploy-activate` has granted it.

## Configuring what gets indexed

`config.yaml` at the repo root is the single source of truth for the indexed repo set. It
is git-versioned, edited by hand, and synced to the workspace by `bundle deploy`; the job
reads it and resolves the concrete repo list on **every run**, so a new repo in a declared
org appears on the next 12-hour tick with no redeploy. Changing the config itself does need
a `make deploy` — that is what re-syncs the file.

```yaml
version: 1

connections:
  - type: github
    users:
      - your-github-username
    orgs:
      - acme
    repos:
      - otherorg/specific-repo
    branches:
      - "release/*"
    exclude:
      forks: true
      archived: true
      repos:
        - "acme/test-*"
      size_mb: 500
```

`users`, `orgs`, and `repos` are **unioned**, then deduplicated by canonical `org/repo`.
`users` and `orgs` are expanded through the GitHub API at runtime; `repos` entries are
taken verbatim with no enumeration call.

### `branches:` — indexing more than the default branch

`branches` is a list of glob patterns (`fnmatchcase`, exact-name match — not a regex)
matched against each repo's branch list, **in addition to** its default branch, which is
always indexed regardless of match. Empty (the default, and every config that predates
this feature) means default-branch-only, with no behavior change and no extra GitHub API
call. Resolved branches are capped at 20 per repo, truncated default-first-then-alphabetical
with a loud warning if a glob matches more. See
[`docs/runbooks/multi-branch.md`](docs/runbooks/multi-branch.md) for the cap/truncation
details, the deploy-grant coupling this feature introduces, and how `branch:`-scoped
queries reach this indexed set at query time.

### Removing a repo or branch

Removing a repo from `config.yaml`, deleting a branch upstream, narrowing a `branches:` glob,
or flipping a repo's default branch all take effect on the **next fully clean index run** — one
where every selected repo and branch resolves and indexes (or validly skips) without any
failure, conflict, or truncated branch discovery anywhere in that run. That run's post-fan-out
reconciliation checkpoint retires the dropped branch's/repo's stale rows; any failure elsewhere
in the same run leaves the whole corpus untouched rather than partially pruned (stale over
destructive). A single clean run that would purge more than half of the currently stored repos
is withheld and logged as an incident signal rather than applied — see
[`docs/runbooks/multi-branch.md` §7](docs/runbooks/multi-branch.md#7-clean-run-corpus-reconciliation)
for the full gate, the shrink guard, and how to complete a large intentional repo removal.

### `exclude` rules

| Key | Default | Semantics |
|---|---|---|
| `forks` | `true` | Drops repos GitHub reports as forks. A fork and its upstream are *distinct* dedup keys, so keeping both doubles the corpus and pollutes ranking with duplicate hits. |
| `archived` | `true` | Drops archived repos. Their SHA never changes, but the indexer re-downloads, re-parses, and (with semantic on) re-embeds them every run regardless — so they cost full price forever. Set `false` if you want them anyway. |
| `repos` | `[]` | fnmatch globs matched against the canonical `org/repo` string, e.g. `"acme/test-*"` or `"acme/*-deprecated"`. |
| `size_mb` | `null` (no cap) | Drops repos larger than this. **GitHub reports repo size in KB; this field is MB** (the comparison is `size_kb > size_mb * 1000`). Note it measures the *git directory including history*, not a tarball of HEAD — a repo with long history and a small working tree can exceed a cap its checkout would not. |

> **Explicit always wins.** `exclude` filters **only** repos discovered through `orgs` and
> `users`. Anything listed by hand under `repos:` bypasses all four rules — an
> `exclude.repos: ["acme/test-*"]` glob will not remove a hand-listed `acme/test-harness`.
> Listing a repo explicitly is an unambiguous instruction, and honouring the filters would
> also force a metadata request per entry purely to apply a rule you did not ask for. To
> drop an explicit repo, delete its line.

Resolution is fail-fast and happens before anything is fetched: a failed enumeration, a
config that resolves to zero repos, or one that resolves past the `max_repos` ceiling
(default 500, raise it via the `max_repos` bundle variable) each exits non-zero having
indexed nothing. Every run logs a per-connection breakdown and the resolved repo names at
INFO — the fastest way to confirm you are indexing what you think you are.

Index on demand with `make index TARGET=dev`; otherwise the job runs every 12 hours.

## Smoke test

```bash
make smoke TARGET=dev                              # health, ready, connectivity
make smoke TARGET=dev ARGS=--expect-indexed        # also assert the corpus is non-empty
make smoke TARGET=dev ARGS=--enable-mcp            # also drive a real search_code call
```

Smoke-testing hits the deployed app, so it needs the MCP app **activated** first
(`make deploy-activate`; see [`docs/mcp.md`](docs/mcp.md)) — `make deploy` ships the app
definition and populates the corpus but never starts the app's compute. `--enable-mcp`
additionally needs a populated corpus. `/ready` is the grant oracle here — the direct-SQL
check runs as the deploying identity and proves connectivity only, so it will pass even when
the app SP is missing its SELECT grant.

## Local development

Requires Python 3.12+ and `uv`.

```bash
make install
make test                 # unit + observability; no external dependencies, no database
make test-integration     # needs an ephemeral Lakebase branch (see below)
make lint                 # ruff check + ruff format --check + mypy
```

This project is **Lakebase-only**: there is no local/CI Postgres image. The integration
suite runs against an ephemeral Lakebase branch — `scripts/ci_branch.py up` (exports
`LAKEBASE_ENDPOINT`/`LAKEBASE_DATABASE`) → `scripts/migrate.py` → `make test-integration`
→ `ci_branch.py down`. CI does exactly this on every PR
([`docs/runbooks/ci-lakebase.md`](docs/runbooks/ci-lakebase.md)); the fixtures build
their own throwaway schemas, so a pre-migrated branch is fine.

`LAKEBASE_ENDPOINT` and `PGHOST` are precedence-ordered, not exclusive: a configured
`LAKEBASE_ENDPOINT` always wins; `PGHOST` selects local mode only in its absence. That
ordering matters because the deployed app's Postgres binding injects `PGHOST` at runtime,
so both are set in production.

Run the server locally with `make run` (binds `DATABRICKS_APP_PORT`, else 8000).

## Reference

- [`docs/mcp.md`](docs/mcp.md) — the MCP server app: bringing it up (`make deploy-activate`),
  the tool surface, response-size limits, and connecting a client
- [`docs/runbooks/multi-branch.md`](docs/runbooks/multi-branch.md) — configuring and
  deploying multi-branch indexing (`branches:` globs, the 20-branch cap, `branch:`
  query semantics, the grant-coupling this migration introduces)
- [`docs/runbooks/semantic-enablement.md`](docs/runbooks/semantic-enablement.md) —
  semantic search (default-on): the preload assumption, opt-out, embeddings, memory notes
- [`docs/runbooks/indexing-parallelism.md`](docs/runbooks/indexing-parallelism.md) —
  parallel indexing: worker sizing, skip-if-unchanged, compare-and-set stamping
- [`docs/runbooks/reference-edges.md`](docs/runbooks/reference-edges.md) — the raw
  call/import edge schema (`reference_edges`, migration `0005`): what it stores, the
  no-symbol-FK design, and the grant-coupling this migration introduces
- [`docs/runbooks/ci-lakebase.md`](docs/runbooks/ci-lakebase.md) — the integration CI
  gate: ephemeral Lakebase branches, prerequisites
- [`docs/runbooks/webui.md`](docs/runbooks/webui.md) — the web UI app: auth, grants,
  rebuilding the frontend, wheel packaging
- `docs/diagrams/*.dot` — Graphviz sources for the images above. The PNGs are committed;
  edit the `.dot` and run `make diagrams` rather than touching them.
- `make help` — every target with its flags
