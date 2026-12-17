[AICB - MCP Server](README.md) &middot; chapter 5 of 12

# 5 Calling tools: conventions, batch and aicb call

Every aicb tool is a request over MCP, but there is more than one way to send it. This chapter covers the four ways a tool can be reached, the two meta-tools `batch` and `measure` that fan out over many read-only queries at once, the one-shot CLI invoker `aicb call`, the parameter aliases the server tolerates, which tools write, and the conventions that hold across the whole catalog.

## 5.1 The four call paths

A tool is reachable through up to four different doors. A tool that works through only one of them is a defect, so the doors are described here once for the whole catalog.

| Path | What it is | What it reaches |
|---|---|---|
| 1 · `tools/call` | The normal MCP path a connected client uses. | Exactly the tools of the **active tool pool**. A name outside the pool is refused even though it is registered. |
| 2 · `batch` / `measure` | The read-only dispatch registry behind the two meta-tools. | The **50 dispatchable tools** (see below). |
| 3 · `aicb call <tool>` | A one-shot invocation from the command line, **without a running server**. | **All 85 tools**, reading and writing alike - this verb has no curation. |
| 4 · `tools/list` | The parameter surface your client is shown. | The same set as path 1: listing and callability are read from one and the same live source, so they cannot disagree. |

How many tools each path reaches, depending on how the server was started:

| Path | Shipped default | Under "Full Select" | With `AICB_MCP_TOOLS=all` |
|---|---|---|---|
| 1 · `tools/call` | **54** | 72 | 85 |
| 2 · `batch` / `measure` | **34** (50 registry entries minus the 16 outside the default pool) | 49 | 50 |
| 3 · `aicb call` | **85** - no curation at all | 85 | 85 |
| 4 · `tools/list` | **54** | 72 | 85 |

Two properties of this table are easy to misread:

- **Path 3 records usage data only with `--db-path`.** `aicb call` does not use the `tools/call` pipeline; given `--db-path`, it writes the same row under the client name `aicb-call`, and without one it records nothing. With **Record MCP tool usage** switched off in the desktop app's settings, neither path 1 nor path 3 records anything (see "What the server records about tool calls").
- **Path 2 records the parent call and a sub-query tally, but no row per sub-query.** The tally is described under "Counting sub-queries" below.

The refusal on path 1 reads:

```
Tool '<name>' is not in the active profile - call list_mcp_profiles to see the profiles and
their tools, then restart the server with 'aicb mcp --mcp-profile <id>' to run under a different one.
```

Under a profile that withholds `list_mcp_profiles` (the built-in `Local` does), the refusal leaves that pointer out and names only the restart.

Every profile starts from the navigation core (the everyday tools plus `list_mcp_profiles`, `list_skills`, `docs`, `server_info` and `usage_report`), but every core tool except `server_info` can be switched off: `Default`, `Full Select` and the two focus profiles keep `list_mcp_profiles` and `list_skills`, so there the current pool is always one call away; `Local` switches both off, and there `server_info` is the tool that is always callable. See "Profiles, pools and facets" for the profiles themselves and for `AICB_MCP_TOOLS`.

## 5.2 `batch`: many read-only queries in one round-trip

`batch` runs several **read-only** queries in one round-trip, sharing one analysis session. It is the right call when you already know you need several answers about the same subject - for example `find_usages` plus `get_type_hierarchy` plus `find_tests_for` for one symbol, `list_insights` followed by `get_insight`, or the markup fan-in trio next to a symbol query.

| Parameter | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `sessionId` | string | yes | - | The session shared by all sub-queries. Accepts the session ID from `analyze_solution` or an absolute `.sln`/`.slnx`/`.slnf` path to self-initialize once. Do **not** repeat it inside the sub-queries. |
| `queries` | array | yes | - | An array of `{ tool, args }` objects. `tool` is a read-only tool name; `args` is that tool's own argument object **without** `sessionId`. `args` may be omitted when the tool takes no arguments. Maximum **16**. |

A query element is exactly `{"tool": "<name>", "args": { ... }}`. The `args` object may also be passed as a JSON **string**, which is unwrapped for you.

Rules and limits:

- **Maximum 16 sub-queries.** Exceeding the limit fails the **whole** batch with an actionable message rather than silently truncating - a silent cap would read as "all of them ran". Split a larger set into several calls. An empty `queries` array is rejected as well.
- **Sub-queries run sequentially**, in the order you list them.
- **A wrong `sessionId` fails the call once, up front** - not once per sub-query. This is also the only self-initialization point: a `.sln` path you pass is analyzed exactly once for all sub-queries.
- **Each sub-query is isolated.** One that fails reports `ok: false` plus its error while the others still answer normally. A cancelled call aborts as a whole, and the server stops the work.
- **A wrong-typed argument is named.** A value of the wrong type (for example the string `"false"` for a boolean) fails that sub-query with an error that names the argument and says that a retry fails the same way; it is never silently replaced by the default.
- **The active pool governs the proxy path too.** A read-only tool that your active profile does not expose is refused per entry, with its own message - exactly as a direct call would be.

The response has the shape `{ results: [ {tool, ok, result | error | omitted} ], count, okCount, omittedCount }`, where `omittedCount` appears only when some answer was omitted:

| Field | Meaning |
|---|---|
| `tool` | The tool name of the sub-query. |
| `ok` | `true` for an answer, `false` for a failure or an omission. |
| `result` | The answer. A JSON-returning tool's answer is nested as a JSON object (not an escaped string); a Markdown-returning tool's answer (for example `get_context` or `explain_symbol`) arrives as a string. |
| `error` | The failure message when `ok` is `false`. |
| `omitted` | The reason an answer was left out of the response budget, with `ok` `false`. It is not a failure. |
| `summary` | On an omitted JSON answer, where the budget has room left: its counts (for example `count`, `totalFound`). |
| `note` | An optional remark beside the answer (for example a slice tool's budget note), omitted when there is nothing to say. |

**Response budget: 9,000 tokens.** A batch whose answers fit the total is returned untouched. Otherwise the small answers come back whole first, and the large answers share what is left. A slice tool (`get_context`, `explain_symbol`, `pack_for_task`) whose share reaches its floor of 8,000 tokens is rendered smaller to fit, and the note says so; a share below that floor, or the answer of any other large tool, is not cut. Such an answer is omitted: it carries `omitted` instead of `error`, `ok` is `false`, and the response counts the omitted answers in `omittedCount`. An omission means the query ran and its answer was left out to keep the batch inline, not that it failed - call that tool directly to get the answer; the omission quotes the size that direct call would return. Where the budget has room left, an omitted JSON answer keeps its counts under `summary` (for example `count` and `totalFound`), so the batch still tells you how large the omitted result is. A note that several answers repeat (the run-wide note about unresolved projects, for example) is sent in full once and referred to in the later answers, so more answers fit the budget. The budget trims only the **answer**; the work was already done. `measure` has no such budget, because it has nothing large to return.

**Identifying a sub-query in an error or omission.** Because several sub-queries may name the same tool, failure and omission messages carry an echo of the sub-query's identifying arguments (`symbol=OrderService`, the first three scalar arguments) - inside the message text, not as a field of its own.

### Why a sub-query was refused

`batch` and `measure` refuse tools for **four different kinds of reason**, and the refusal message names which one applies. Only the first is about writing.

| # | Reason | Example names in the message |
|---|---|---|
| 1 | It **mutates session state or writes** - the read-only boundary. | `analyze_solution`, `refresh_session`, `apply_solution_config`, `save_session`, `remember_codebase`, `export_markdown`, `install_agent_hooks` |
| 2 | It needs a **second state** - another session or a stored snapshot, which one shared session cannot express. | `semantic_diff`, `diff_review`, `verify_claim`, `compare_with_previous` |
| 3 | **Recursion** - the meta-tools themselves. | `batch`, `measure` |
| 4 | It is **read-only but a poor batch member**: a heavyweight walk, renderer or multi-file payload whose answer would routinely exceed the response budget and be dropped after the work was paid for. | `evaluate_change_set`, `init_solution_config`, `prepare_task`, `review_context` |

Note: the names in each bracket are **examples, not the whole group**, and the message shows only those your active profile serves. A tool's absence from those lists does not mean it writes anything - it only means the reason does not name it. The message itself says so. In particular, a number of non-dispatchable tools must be called directly (for example `docs`, `server_info`, `list_mcp_profiles`, `usage_report`, `solution_config_status`, `check_solution_config_drift`). A refused tool that takes no session at all (`docs`, `server_info`, `list_mcp_profiles`, `usage_report`) gets none of the four reasons; its refusal says instead that it takes no session, is not entered in the dispatch, and should be called directly. The last two are observational in purpose: they only read the configuration. They never insert a solution row in the configuration database, although they upgrade an older database's schema when they open it.

Every tool name the refusal carries besides the refused one - the example brackets and the final `Available:` line - is one your active profile serves, so the message never points at a tool you could not call. A read-only tool that the server registers but your profile withholds gets its own short refusal instead, without a list.

A sub-query naming a tool the server does not register at all gets a different opening sentence - "is not a tool this server registers at all - check the spelling first" - so a typo and a real tool at the dispatch boundary are distinguishable. An empty tool name is reported as a malformed query object, not as a bad tool name.

### The 50 dispatchable tools

These are the tools `batch` and `measure` can dispatch (alphabetical, as the refusal message prints them):

```
architecture_overview · assert_absence · call_graph · calls_external · check_doc_drift ·
check_pattern_drift · confidence_map · coverage_gaps · describe_api_surface ·
detect_circular_dependencies · explain_symbol · find_binding_usages · find_by_attribute ·
find_by_code_traits · find_by_complexity_and_coverage · find_by_concurrency_risk ·
find_by_event_subscription · find_by_resource_leak · find_by_returns_semantic ·
find_by_semantics · find_by_side_effects · find_dead_code · find_god_objects ·
find_implementations · find_overrides · find_production_dead · find_resource_usages ·
find_sap_form_items · find_structural_twins · find_symbol · find_tests_for ·
find_unresolved_bindings · find_usages · get_context · get_diagnostics · get_insight ·
get_type_hierarchy ·
impact_of_change · instantiation_sites · lifecycle_of · list_insight_producers ·
list_insights · list_skills · pack_for_task · resolve_injection · solution_metrics ·
symbol_metrics · symbol_signature · trace_flow · type_dependency_path
```

Sixteen of them are outside the shipped default pool. Fifteen (`check_doc_drift`, `check_pattern_drift`, `confidence_map`, `find_by_code_traits`, `find_by_complexity_and_coverage`, `find_by_concurrency_risk`, `find_by_resource_leak`, `find_by_returns_semantic`, `find_god_objects`, `find_production_dead`, `find_structural_twins`, `lifecycle_of`, `list_insight_producers`, `trace_flow`, `type_dependency_path`) dispatch under "Full Select", `AICB_MCP_TOOLS=all`, or a profile that exposes them; `find_sap_form_items` dispatches where its opt-in bundle `sap-b1` is switched on (or under `AICB_MCP_TOOLS=all`). Each is refused per item otherwise. `list_skills` and `list_insight_producers` take no session: as sub-queries they run and ignore the shared session. The other 35 registered tools are not dispatchable at all - call them directly.

### Counting sub-queries

A `batch` (and `measure`) parent call records **what it dispatched**, so a tool reached only through `batch` no longer reads as never called:

- One increment per dispatched sub-query, grouped by tool name, plus a separate error counter. The user-visible form is `subQueries: [{ tool, calls, errors }]`.
- A sub-query counts as **failed** when it threw **or** was refused by the active pool. A refusal is a statement about your **profile**, not about the tool, so this error count is not comparable with a normal tool row's error rate.
- An unrecognized tool name collapses into the single literal `(unknown)`, so a typo cannot grow the key space - and the count itself is a signal about guessed tool names.
- **Not counted:** duration, result size, error text, and no row per sub-query. Correlation back to the caller is positional and by tool name only.
- When nothing was dispatched the tally is `null`, which applies to every ordinary (non-fan-out) call. Rows recorded before the tally existed simply omit it.
- **`measure` sub-queries are excluded from the aggregation.** `measure` rows are written, but every reader filters them out: it runs the tool fully, yet the caller consumes the **size** of the answer rather than the answer.

The tally is reported by `usage_report` under `subQueries` (uncapped, sorted by call count), and in the GUI's **MCP Usage** panel as the `Batch` column. Its tooltip is the exact reading instruction: *"How often the tool was DISPATCHED as a sub-query inside a batch. Those calls record no row of their own, so before this column a tool used only through batch read as never called. Read it as attempts, not runs: a sub-query the active profile refused, or one that failed on its arguments, is counted here too. measure is excluded - it runs the tool fully, but the caller consumes the SIZE of the answer rather than the answer."* The neighboring `Calls` column counts only direct calls.

## 5.3 `measure`: size an answer before you pull it

`measure` answers "how big **would** this answer be" - the exact token count, without returning the answer. Use it to decide before you pull: whether a call is worth making, which `budget` to pass to a slice tool (`get_context`, `explain_symbol`, `pack_for_task`), or whether to narrow `scope` first.

`measure` takes the **same parameters as `batch`** (`sessionId`, `queries`, maximum 16) and dispatches through the same read-only registry, so it accepts exactly the 50 tools above and refuses the same tools with the same refusals.

The response is `{ measurements: [...], count, okCount, totalTokens }`. Per entry:

| Field | Meaning |
|---|---|
| `tool` | The measured tool name. |
| `ok` | Whether the query succeeded. |
| `tokens` | The real tokenizer count (`cl100k_base`) of the exact text the tool would return. |
| `chars` | The character count of that text. |
| `returned` / `totalFound` / `truncated` | Passed through when the measured tool answers with a capped envelope, so you also see whether you would be seeing everything. Several axes sum, and `truncated` is `true` if any axis truncated. |
| `budgetNote` | For the Markdown slice tools, which have no envelope: the renderer's budget disclosure, passed through verbatim. If it says types were dropped, the answer you are pricing is already cut and a larger `budget` is what buys it back. |
| `error` | The failure message when the query failed. |
| `note` | An optional disclosure, as in `batch`. |

`totalTokens` is the summed cost of all measured queries, so you can weigh several candidate calls without adding them up yourself.

Note: `measure` does **not** make a query cheaper to run. The server does the full work either way; only inspecting the answer becomes cheap - roughly 50 tokens instead of the answer. Measure to **decide**, then call once; do not measure every call by reflex.

Note: `measure` has exactly one steering deviation. For `export_markdown` - which cannot be dispatched and whose render can be tens of megabytes - the refusal does not say "call it directly" but gives the cheaper advice: give it an `outputPath`, which renders once, writes the file and returns the exact character count.

## 5.4 `aicb call`: one-shot invocation without a server

`aicb call <tool>` invokes one MCP tool from the command line without starting a stdio server. It is meant for validating any tool - including a brand-new or non-default-pool one - in a single process. Each call that names a solution is its own process and analyzes the solution again (seconds to minutes on a large one; only the MSBuild load is cached between calls), so for several questions use `aicb mcp`, whose session keeps the analysis warm. `aicb call --help` says the same.

```
aicb call <tool> [--sln <path>] [--arg name=value]... [--db-path <path>] [--batch-budget <tokens>]
```

| Option | Meaning |
|---|---|
| `<tool>` | The MCP tool name to invoke, for example `find_usages`, `find_production_dead`, `server_info`. |
| `--sln <path>` | Absolute `.sln` path, bound to the tool's `sessionId` or `solutionPath` argument. Self-initializes and analyzes it once. Omit it for a tool that needs no session, such as `server_info`. |
| `--arg name=value` | A tool argument. Repeat the option for each argument, for example `--arg symbol=OrderService --arg includeTests=true`. |
| `--db-path <path>` | Optional config DB, the same one the GUI uses. DB-defaulting tools and self-init then apply its per-solution configuration, and templates render as on the server: `prepare_task` answers `render: template`, and `get_context`, `pack_for_task` and `explain_symbol` read the active profile's token budget. Without it the tool runs DB-free. |
| `--batch-budget <tokens>` | For `call batch` only: the total token budget its answers share. The default is 9000, the MCP default. stdout has no inline limit, so a script may raise it to get large answers whole. |

Examples:

```
aicb call server_info
aicb call find_usages --sln C:/repo/App.sln --arg symbol=OrderService
aicb call find_implementations --sln C:/repo/App.sln --arg symbol=IInsightsService
aicb call export_model --sln C:/repo/App.sln --arg outputPath=C:/out/App.model.json
aicb call batch --sln C:/repo/App.sln --arg queries='[{"tool":"find_usages","args":{"symbol":"OrderService"}},{"tool":"get_type_hierarchy","args":{"typeName":"OrderService"}}]'
```

**How an argument is resolved.** In this order: an explicit `--arg name=value`; the accepted alias spelling of that tool (see below; the real name always wins); for `sessionId` and `solutionPath` only, the value of `--sln`; the parameter's default; otherwise an error of the form `missing required argument '<name>': pass --arg <name>=<value>` (plus `(or --sln <path>)` for a session parameter). A `--arg` token without `=` is a user error, and so is an argument name the tool does not take: the call is refused with the tool's real parameter list, as on the server (names are compared without regard to case here).

**How a value is converted.** `string`, `bool`, `int`, `long`, `double`, `enum` (case-insensitive) and `string[]` (a JSON array or a comma-separated list) are read directly. Any other type is deserialized from JSON with the same options as `tools/call`, which is how a complex argument such as `batch`'s `queries` can be passed as `--arg queries='[...]'`. Windows PowerShell 5.1 strips the double quotes from a native program's arguments, so such a value arrives without them; there, write each double quote as `\"` (`--arg 'queries=[{\"tool\":\"find_usages\"}]'`), or run the command from PowerShell 7.3 or later, cmd or bash. For a value that holds a space, put `--%` before the first `--arg` and double-quote the whole argument (after `--%` PowerShell passes the rest of the line to the program as written, expanding only `%NAME%` variables). Windows PowerShell 5.1 also writes a redirected output file (`1> file`) as UTF-16 with a byte order mark; when a UTF-8 JSON reader follows, redirect under PowerShell 7 or `cmd /c`. When a rejected value looks like JSON with every double quote removed, the error is followed by a `hint:` line that says so, and the help of `--arg` names the same rule. Numbers are read with the invariant culture: write `0.6`, not `0,6`. A decimal comma is rejected with a hint naming the cause, because on a German, French or Spanish desktop `0,6` looks perfectly well formed.

**Output and exit codes.** A string result is printed unchanged; anything else is serialized as JSON. The result goes to **stdout**, so it can be piped or inspected. Diagnostics and warnings go to **stderr** - including the progress of `analyze_solution`, which has no client to notify here and therefore reports on stderr, and the load progress whenever the call first analyzes a solution through `--sln`. A call can be cancelled while it loads. Where a note would follow a JSON array - for example the built-in-profile note of `list_insights` without `--db-path` - it is written to stderr as well, so stdout stays one JSON document. The answer carries the same session-wide notes the MCP server adds: the staleness disclosure (see "The staleness disclosure"), `nothingToAnalyse` on a solution without any C# project, and the configuration-database note. Exit codes: `0` success, `1` user error (unknown tool, missing or invalid argument, the tool's own actionable error), `2` unexpected failure, `3` cancelled.

An unknown tool answers `unknown tool 'X'. Available tools: ...` and lists the whole assembly - which is correct here, because this verb has no curation.

Note: `aicb call` reaches **every** tool, including the writing ones, and nothing stops you from invoking `save_session` or `apply_solution_config` through it. Two practical limits apply:

- Tools that need a live solution require a successful MSBuild registration; tools that analyze a solution fail if that is unavailable, while session-less tools still run.
- Tools with a DB default need `--db-path`. Without it the telemetry sink is a null sink, so `usage_report` answers `available=false`. Missing optional paths produce `dbPath is required` in `save_session`, `compare_with_previous`, `diff_public_contract`, `apply_solution_config` and `solution_config_status`. The required `dbPath` argument of `remember_codebase`, `refresh_remembered`, `import_constellation`, `list_remembered` and `recall_codebase` is rejected earlier by the command binder as `missing required argument 'dbPath'`.

## 5.5 Parameter aliases

The server accepts a second spelling for some parameters. `tools/list` keeps advertising the **real** name only: an alias is a tolerance, not a contract change. `usage_report` counts how often an alias was applied per tool (`aliasApplied`), so the tolerance stays measurable.

| Tool | Real parameter | Also accepted |
|---|---|---|
| `find_implementations` | `interfaceName` | `symbol`, `interface` |
| `instantiation_sites` | `typeName` | `symbol` |
| `get_type_hierarchy` | `typeName` | `symbol` |
| `lifecycle_of` | `typeName` | `symbol` |
| `find_symbol` | `query` | `symbol`, `name` |
| `resolve_injection` | `interface` | `symbol`, `interfaceName` |
| `find_overrides` | `methodName` | `symbol` |
| `call_graph` | `method` | `symbol` |
| `find_by_attribute` | `attribute` | `attributeName` |
| `calls_external` | `pattern` | `apiName` |
| `export_markdown`, `prepare_task`, `pack_for_task` | `facet` | `slot` |
| `export_model` | `sessionId` | `solution` |

The real name always wins: if you pass both, the canonical argument binds and the alias is the one that is dropped. Aliases are accepted on all three binding paths - `tools/call`, a `batch`/`measure` sub-query, and `aicb call`.

Note: `analyze_solution(path)` is deliberately **not** aliased. It takes three path-shaped parameters (`solutionPath`, `layerProfile`, `dbPath`), so a bare `path` does not identify one, and a silently wrong bind would be worse than the honest failure it replaces.

## 5.6 Arguments a tool does not take

The MCP SDK binds the arguments it recognizes and drops the rest without a word. aicb refuses such a call instead of answering it: a call that names an argument the tool does not declare fails before the tool runs, and the error names the unknown arguments - up to eight of them, then `(+N more)` - followed by the tool's real parameter list, required ones marked `(required)` (the message is quoted under "Unknown arguments are refused"). Accepted aliases are resolved first, so a call that used one is not refused.

In `batch` and `measure` the refusal cannot ride on the call envelope, because the entry point only sees `{sessionId, queries}`. It therefore applies per sub-query: the sub-query that sent the name reports `ok: false` with the refusal as its `error`, and the others still answer. `aicb call` refuses the same way and compares names without regard to case.

## 5.7 Which tools write

Thirteen of the 85 tools change something and are not marked read-only in `tools/list`; **72 are read-only**. Of the thirteen, four only change the in-memory session state, and nine can write to your file system or a database. No writing tool modifies source code that Roslyn reads.

| Write target | Tools | Notes |
|---|---|---|
| **Session state only** (in memory) | `analyze_solution`, `refresh_session`, `recall_codebase`, `close_session` | Nothing on disk changes. `close_session` drops a solution's cached sessions. |
| **File system, path named by the caller** | `export_markdown`, `export_model` | `export_markdown` writes the rendered Markdown only when `outputPath` is set; without it the render is returned instead. `export_model` always writes its `outputPath`, and replaces only an empty file or a model an earlier export wrote; any other file is left alone and the call is refused (`foreign-file`). It is therefore listed as not destructive. |
| **File system, inside the project directory** | `apply_solution_config`, `install_agent_hooks` | The only two tools that write into your repository: `apply_solution_config` writes the git-tracked `<SolutionName>.aicb.json` sidecar next to the `.sln` (commit it so the configuration travels with the repo; called with only `domainRulesJson` or `layerRulesJson`, it writes the sidecar alone and no database row); `install_agent_hooks` writes the guard script plus the harness wiring (`.claude/settings.json`, `.codex/hooks.json` or `opencode.json`; for Claude Code also the skill-sync hook) - and only inside the directory of the analyzed solution. |
| **aicb database** | `save_session`, `remember_codebase`, `refresh_remembered`, `import_constellation`, `apply_solution_config`, `diff_review` (with `recordRegressions: true`) | These tools write rows. See the `dbPath` note below. `solution_config_status` and `check_solution_config_drift` are listed separately: they only read, never insert a solution row, and upgrade an older database's schema when they open it. |

Every writing tool discloses its write in its own `tools/list` description. `diff_review` writes only on explicit opt-in and says so: *"Read-only unless you pass recordRegressions."*

Note: for `save_session`, `apply_solution_config` and `diff_review(recordRegressions: true)`, an omitted `dbPath` resolves to the server's **standard config DB - the same database the GUI uses**. The caller then writes into the application's live data without the call looking like it. Pass an explicit `dbPath` if that is not what you want. The memory tools are the opposite: `remember_codebase`, `refresh_remembered` and `import_constellation` require an explicit `dbPath` and never fall back to the standard config DB. When no DB is configured at all, `diff_review(recordRegressions: true)` writes nothing, still succeeds, and reports the reason in `regressionLog.skippedReason`.

Note: one write is not a tool's. With **Keep agent skill files in sync** on (the default), the server itself rewrites the aicb-written skill files of the project it was started in after its first session there - only their aicb part, creating and deleting nothing. `server_info` says so on that project's `SKILL` line. See "Keeping the skills in step: `aicb skills sync`".

## 5.8 Recurring conventions across the catalog

So the individual tool reference does not have to repeat them, the cross-cutting rules are collected here.

### `sessionId` and self-initialization

Most tools are session-bound: their first parameter is `sessionId`, and it accepts either the session ID returned by `analyze_solution` (or by `recall_codebase`) **or** an absolute `.sln`/`.slnx`/`.slnf` path, which self-initializes the analysis once. In `batch` and `measure` the session is passed once at the top level and shared by all sub-queries. Session-less tools include `server_info`, `usage_report`, `list_skills`, `list_mcp_profiles` and `docs`. See "Sessions and staleness" for the session lifecycle.

### `scope`

Almost every fact query takes `scope`, default `"solution"`, or a **namespace prefix** such as `"MyApp.Core"` to narrow it. A scope can also be a **type's full name**: `"MyApp.Orders.Reader"` selects that type and its nested types (never `MyApp.Orders.ReaderX`), and a type in the global namespace, such as `Program`, can be named too. Two exceptions:

- `find_resource_usages` and `find_binding_usages` take a **path substring** of the markup files instead.
- `get_diagnostics` treats `scope` explicitly as a **post-filter, not a narrowing of the work**: it is a file-path substring (`/` and `\` alike, case ignored), all projects are compiled either way, so `scope` saves response tokens, not time.

### `includeTests`

The default is `false` almost everywhere - the tools report production code first. Most tools say when the filter actually removed something by returning a dedicated count:

| Field | Reported by |
|---|---|
| `testMatchesFiltered` | the `find_by_*` queries and `calls_external` |
| `testMethodsFiltered` | `find_dead_code`, `symbol_metrics` |
| `testTypesFiltered` | `find_dead_code` |
| `testImplementationsFiltered` | `find_implementations` |
| `testRegistrationsFiltered` | `resolve_injection` |
| `testUsersFiltered` | `find_usages` (only on `includeTests: false`) |

`detect_circular_dependencies` is the exception: it excludes test projects when `includeTests` is false but has no filtered-count field, so namespaces or cycles removed with the test graph are undisclosed. Another exception with a different meaning is `prepare_task(includeTests)`, whose default is `true` and which controls whether the **covering tests are bundled into the answer** - not which code is searched. `find_usages(includeTests)` defaults to `true` as well; `false` leaves the users declared in test projects out before its 100-item cap and counts them in `testUsersFiltered`.

### The capped envelope

Many list answers come as `{ items, count, totalFound, truncated }`. `count` is the length of the list you received, `totalFound` the true total, and `truncated` says whether anything was cut. Typical caps:

| Cap | Where |
|---|---|
| 200 | most fact queries, semantics and markup queries, `describe_api_surface` |
| 100 | `find_symbol`, `find_usages`, `find_implementations`, `find_overrides`, `get_type_hierarchy` derived types, diff lists, `find_structural_twins`, dependency cycles |
| 50 | `symbol_signature`, `find_tests_for` |
| 20 | `impact_of_change` direct impact |
| 500 edges | `call_graph` |

### `nearest`

When a name resolves to nothing, many tools add a `nearest` suggestion - the closest declared name, or a declared name the query only begins - instead of returning a bare empty list. That distinguishes "you misspelled it" from "this symbol really has no matches". It is present on `find_symbol`, `symbol_signature`, `find_usages`, `impact_of_change`, `symbol_metrics`, `instantiation_sites`, `get_type_hierarchy` and `resolve_injection`, and as a did-you-mean inside the `hint` of `find_implementations`. `find_implementations` and `find_tests_for` can also carry `nearest` when nothing matched, and a not-found answer of `explain_symbol` or `get_context` names the nearest declared name in its text.

### Qualified type names

Most tools that take a type accept, besides the simple name, a qualified name such as `MyApp.Orders.Order` or `Outer.Inner`, and the reflection spelling `Outer+Inner`. Among them are `find_usages`, `impact_of_change`, `find_implementations`, `get_type_hierarchy`, `find_tests_for`, `get_context`, `explain_symbol`, `call_graph`, `symbol_metrics`, `instantiation_sites`, `lifecycle_of`, `trace_flow`, `type_dependency_path`, `find_structural_twins` and `find_by_event_subscription`; `trace_flow` also takes a `Type.Method` endpoint, and `calls_external` reads `Outer+Inner`. A qualified name names a solution type only by its full name. It is read as the type when no other type in your solution has the same simple name. Where another one does (in another namespace or another outer type), `find_usages`, `impact_of_change` and `review_context` answer for the named type alone, with a note, and `type_dependency_path` ends only on the types its endpoint names; the other tools decline with a note instead of guessing. Types outside the solution play no part in this: an outside type that shares a name with yours, or a name the compiler could not bind, does not credit your type.

### One overload: a parameter list

`find_usages`, `impact_of_change`, `find_tests_for` and `review_context` accept a member written with a parameter list, such as `Order.Save(int, string)`, and answer for that one overload instead of all overloads of the name. Parameter names, `ref`/`out`/`in`/`params` and tuple element names are ignored, so `Save(int count, string)` selects the same overload. Tools that do not select by overload say so.

### Names several types declare

A bare member name such as `Save` that several types declare is a union of all of them. `find_usages`, `impact_of_change`, `find_tests_for` and `instantiation_sites` then carry `namesakes`: up to five of those types (the rest counted) and a qualified form to ask instead. Names that differ only in case (`Make` and `make`, `Token` and `token`) are not namesakes: each keeps its own users, callers, dependencies and coupling, also in exported Markdown. `instantiation_sites` and `lifecycle_of` match a type name as written; a name that matches nothing as written is answered for the one type spelled like it ignoring case (`matchedAs`), and with two or more such spellings none is picked and `caseCandidates` names them.

### `note`

A leading `note` field qualifies an answer that would otherwise be misread - above all the zero. The recurring pattern: a zero gets a denominator (how much was examined at all) and an explanation of which constructs the detector structurally cannot see.

### `incompleteProjects`

If the analysis run could not resolve a project's references, a `note` leads **every** answer of the fan-in family, non-empty ones included: such a run is short by ordinary edges. The cross-check is `get_diagnostics`, which reports the affected projects as `incompleteProjects` together with their suppressed-diagnostic counts, their dependent projects and, where it can tell, the `cause` with its remedy. The note names the same unrestored projects and the same restore command as `get_diagnostics`: where the solution itself does not build an affected project, it names the `dotnet restore "<project file>"` that works for it instead of a restore of the solution, which skips it. A project that declares no code of its own (a packaging project, for example) is not counted as incomplete. The note also names the projects a compilation lacks because it reaches them only through another project, and names `DisableTransitiveProjectReferences` and `PrivateAssets="all"` as gaps a restore does not close.

A narrower qualifier of the same kind is `generatedCodeNote`. It appears when a source generator or the WPF markup compiler did not run in the project that declares the answer's subject, or in a project depending on one, and it names the generators that did not run together with the repair `get_diagnostics` gives for its `generatedCodeGaps`. It rides on populated answers as well. It is carried by `find_usages`, `impact_of_change` (ahead of `risk`), `instantiation_sites`, `find_tests_for`, `find_implementations` (on an empty answer also when generated code is missing below the interface's project) and `get_type_hierarchy`. `find_dead_code` marks each candidate in such a project with `missingGeneratedCode: true` and counts them in its `generatedCodeNote` - treat them as unjudged, not as dead. `find_symbol` and `symbol_signature` add the sentence to `generatedSourcesNote` on a zero hit.

### Source-generated code

Code that a source generator writes in the analysis is part of the answers in two ways:

- **Its uses count.** What generated code calls, reads or names is a use like any other, so a type or member used only from generated code has a user instead of looking unused. Such a user is labelled with the generated document's path inside the project and the suffix ` (generated)`. Generated documents compiled from `.razor`, `.cshtml` or XAML markup are left to the markup readers and credited to the markup file, so a binding is not counted twice; an element with `x:Name` counts as one user, its view.
- **Its declarations are found.** Types and members a generator declares are found by `find_symbol`, `symbol_signature`, `find_usages`, `impact_of_change`, `find_implementations`, `get_type_hierarchy`, `find_overrides`, `find_tests_for`, `call_graph` and `instantiation_sites`, and are marked: `find_symbol`, `symbol_signature`, `find_implementations` and `instantiation_sites` rows carry `generated`, the label of the generated document (a `symbol_signature` row's `file` is then that label, usually not a file on disk); `find_overrides` and `get_type_hierarchy` rows read ` (generated)`. A call that binds to a generated method is not credited to a handwritten namesake. `explain_symbol`, `get_context`, `pack_for_task` and `prepare_task` handle a type a generator writes whole; its code block says it has no source on disk.

Dead code, metrics, insights and exports still consider handwritten code only: nothing a generator declares is judged. A declaration that only markup-compiled code holds (a `.razor` `@code` member, a field a XAML file names) is not indexed, and a zero answer says so with a count of those documents; on a code-behind type, the note names the markup file and the `x:Name` field.

### Multi-targeted projects

A project with several target frameworks is analyzed in every one of them. A type's users include the references made in every target framework, not only the newest one, and a type or member that only an older target framework declares (inside `#if` blocks) is found by the lookup and fan-in tools instead of answering `not_found`, listed under that framework's project instance. `find_usages`, `impact_of_change` and `solution_metrics` count this way, and `explain_symbol`, `get_context`, `pack_for_task`, `prepare_task` and `architecture_overview` count the same, so their numbers match. Two different projects that share a name are not merged.

The same holds for calls: `call_graph` and `trace_flow` follow the calls every target framework's build makes, and `find_tests_for` counts a call that any build of a shared helper makes. `get_context`, `pack_for_task` and `prepare_task` use a method that only an older target framework declares as a starting point, follow it as a callee and render it; their METHOD_GRAPH, METHOD_USED_BY_GRAPH and ENTRY_POINT_FLOW sections read the calls of every build, and a METHOD block says how many calls only another build makes. `coverage_gaps` counts the builds of one test project as one test project. `find_dead_code`, `find_by_attribute`, `find_by_event_subscription` and `calls_external` name a multi-targeted project by the builds that declare a row, and by its plain name where all builds do; `find_symbol` and `symbol_signature` name such builds in `builds` (where not all builds declare the row), and list a member that one build declares differently, or at another line, as its own row; and `find_tests_for` and `review_context` rows carry `logicalProject`, the project name without the target framework, beside `project`. Rows of two projects at the same file and line name their project in `find_usages`, `impact_of_change` and `symbol_signature`.

### Visual Basic and F# projects

aicb analyzes C# only. Where a solution also holds Visual Basic or F# projects, `analyze_solution` names them in `notAnalysed`, and where a symbol is reachable from such a project, `find_usages`, `impact_of_change` and `find_dead_code` say `NOT ANALYSED` in their note and name the projects (`instantiation_sites`, `find_implementations`, `get_type_hierarchy`, `find_overrides`, `find_tests_for`, `review_context`, `call_graph` and `explain_symbol` also say when such a project can hide a use), and `architecture_overview` says that its Ca figures count C# references only: a use there leaves no edge, so the counts cover the C# code alone. A zero lookup answer and the markup tools' zero result say the same where those projects are involved. A solution without any C# project carries `nothingToAnalyse` on every session-bound answer (`NOTHING TO ANALYSE: ...`; a Markdown answer gets a `<!-- nothing-to-analyse: ... -->` comment), so its empty results are not read as findings about the code.

### Recall safety

Many tools state in their own description that they "work on recalled sessions" - they read persisted Roslyn facts and therefore answer on a session recalled from a database snapshot. The **live-only** tools are marked separately:

`get_diagnostics`, `check_doc_drift`, `init_solution_config`, `check_solution_config_drift`, `resolve_injection`, `evaluate_change_set`, `diff_review` (both sessions must be live), and `find_unresolved_bindings`, which runs against the live analysis and reports no findings on a recalled snapshot - and says so when the session looks recalled. `refresh_session` likewise rejects a recalled session; use `refresh_remembered` or `analyze_solution` to get a live one.

The run facts behind several notes are stored with the snapshot, so a recalled session carries the same notes as the live one: which `.cshtml` views the Razor generator did not compile (`VIEWS NOT READ`), which generated C# the index skipped, which Razor components exist only in markup, which projects were compiled without a generator's code (`generatedSourcesNote`, `generatedCodeNote`, `missingGeneratedCode`), and the creations, external calls and side effects of top-level statements. A session recalled from a snapshot stored before a fact was recorded cannot know it, and says so instead of answering as if nothing was missing. Each such note names `refresh_remembered` as the remedy:

| Note opens with | Appears on |
|---|---|
| `VIEWS NOT KNOWN` | where `VIEWS NOT READ` would: a zero fan-in of `find_usages` or `impact_of_change`, and a non-empty candidate list of `find_dead_code` or `find_production_dead` |
| `GENERATED CODE NOT KNOWN` | a zero-hit `find_symbol` or `symbol_signature`; a `not_found` answer of `find_usages`, `impact_of_change` or `get_type_hierarchy`, a plain typo included; the fan-in, construction, declaration and tests answers about a declared subject; an empty `find_implementations` for an undeclared name; a non-empty `find_dead_code` list |
| `TOP-LEVEL CREATIONS NOT KNOWN` | `instantiation_sites`, `lifecycle_of` and the `find_usages` constructor form `Type.Type`, also on a populated answer, where the scope admits top-level sites |
| `TOP-LEVEL EFFECTS NOT KNOWN` | an unscoped `calls_external` query and an unscoped `find_by_side_effects` query other than `purity='pure'`, also on a populated answer |

A snapshot written by an earlier version lacks all of these facts, so on such a recalled session many answers carry one of the notes, even for a solution that has no views or top-level statements. `refresh_remembered` clears them.

---

[&larr; 4 Profiles, pools and facets](04-profiles-pools-and-facets.md) &middot; [Contents](README.md) &middot; [6 Tool reference: orientation, sessions and symbols &rarr;](06-tool-reference-orientation-sessions-and-symbols.md)
