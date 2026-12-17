[AICB - MCP Server](README.md) &middot; chapter 4 of 12

# 4 Profiles, pools and facets

An MCP profile is one self-contained MCP working environment. It decides four things:

| Axis | What it controls | Where you set it |
|---|---|---|
| Tools | which tools `tools/list` shows and `tools/call` accepts | `Facets` and `Tools` tabs of the profile editor |
| Instructions | the working style the server sends to the model on connect | `Style` switches on the `Facets` tab, `Instructions` tab |
| Rendering | the context template per kind of work, plus output notation, token budget and overshoot tolerance | template pickers on the `Facets` tab, `Output` tab |
| Session freshness | whether and when the server re-analyzes after your edits | `Session` tab |

Besides these four axes a profile also chooses how long the tool descriptions are that `tools/list` serves - full or compact (`Tool Descriptions` on the `Tools` tab); the tools and their parameters stay the same either way.

Exactly one profile is active, and only the active profile drives the server. The active profile is fixed for the lifetime of a server process - there is no runtime switch tool, and `list_mcp_profiles` is read-only. All profiles live in the config DB, by default `%APPDATA%\AIContextBuilder\user-data\aicb.acb`, which is the same database the GUI uses. A normal `aicb mcp` start resolves that database automatically, so the profile you activated in the GUI applies without any argument; pass `--db-path <db>` to work against a different database.

Five profiles ship with the product; everything else is a custom profile you create, duplicate or fine-tune in the GUI.

## 4.1 Pools: what the server registers and what it delivers

The server registers **85 tools** in **31 tool classes**. Registration is wholesale; what you actually see is the **active pool**, applied on every request by two filters that read the same name source. The active profile behind it is fixed at server start:

- **Listed** - `tools/list` is narrowed to the active pool.
- **Callable** - a call guard refuses every tool the listing hides, with this message:

```
Tool '<name>' is not in the active profile - call list_mcp_profiles to see the profiles and
their tools, then restart the server with 'aicb mcp --mcp-profile <id>' to run under a
different one.
```

The pointer to `list_mcp_profiles` appears only where the active profile serves that tool; under a profile that withholds it, such as `Local`, the message reads `... - restart the server with 'aicb mcp --mcp-profile <id>' to run under a different one.` A refusal never sends the agent to a second tool it would also be refused.

`batch` and `measure` apply the same check per sub-query, so a sub-query naming a tool outside the active pool is refused item by item rather than silently executed.

### The three pool states

`list_skills` groups every registered tool into exactly one of three lists. Under the shipped `Default` profile:

| Group | Count | Meaning |
|---|---|---|
| `inPool.core` | 24 | the navigation core exposed by the shipped Default profile; core tools appear in no facet menu |
| `inPool.extras` | 30 | the rest of the active pool |
| `outOfPool` | 31 | registered, but the active pool does not expose it |

The `outOfPool` list mixes three causes, and the way out differs per cause:

1. **18 tools the `Default` profile withholds.** They stay in the lean core and in facet menus, so switching to `Full Select` is enough.
2. **Four bundle tools.** `compare_public_api` (bundle `api-surface`), `export_model` and `close_session` (bundle `model-export`) and `find_sap_form_items` (bundle `sap-b1`) reach no facet menu at all; they become available through their opt-in bundle (see "Opt-in bundles") or through `AICB_MCP_TOOLS`. A direct call to one of them while its bundle is off is refused with the exact way to switch the bundle on.
3. **Nine tools that no facet menu and no bundle names.** Only `AICB_MCP_TOOLS` exposes them - not even `batch`/`measure` can reach them: `import_constellation`, `inspect_session`, `list_constellations`, `list_remembered`, `list_run_templates`, `list_sessions`, `recall_codebase`, `refresh_remembered`, `remember_codebase`. `list_skills` names them in its own `uncatalogued` section and states why: they are session and memory plumbing plus aicb database browsing, not tools about the analyzed solution.

### The navigation core

The core is the profile's starting surface before per-profile exclusions. Its 24 tools, grouped the way the `Tools` tab shows them:

| Group | Tools |
|---|---|
| Analyze & render | `analyze_solution`, `export_markdown`, `refresh_session`, `get_diagnostics` |
| Navigate symbols | `find_symbol`, `symbol_signature`, `find_usages`, `find_implementations`, `find_overrides`, `get_type_hierarchy`, `impact_of_change`, `find_tests_for`, `call_graph` |
| Context bundles | `get_context`, `explain_symbol`, `pack_for_task` |
| Service & discovery | `server_info`, `usage_report`, `batch`, `measure`, `list_mcp_profiles`, `list_skills`, `docs`, `install_agent_hooks` |

The core is never part of a facet menu - the two are added up, not merged, so a facet counter never counts a core tool twice. Every profile composes its tool set as: the core, plus the union of the enabled facets' menus, plus any opt-in bundle tools, minus the core tools you switched off on the `Tools` tab.

### What the `Default` profile withholds

`Default` enables all nine facets but narrows every facet menu by one shared list of 18 tools:

| Tool | Why it is withheld |
|---|---|
| `find_production_dead` | the least reliable of its family; `find_dead_code` stays available |
| `find_structural_twins` | reports similarity, not equivalence |
| `find_by_resource_leak` | low call volume, weak precision |
| `find_by_concurrency_risk` | its signal direction changed repeatedly |
| `check_doc_drift`, `check_pattern_drift`, `confidence_map`, `find_by_code_traits`, `find_by_complexity_and_coverage`, `find_by_returns_semantic`, `find_god_objects`, `lifecycle_of`, `list_insight_producers`, `trace_flow`, `type_dependency_path` | long tail: called too rarely to earn a schema in every prompt |
| `diff_public_contract`, `diff_review`, `semantic_diff` | two-session comparisons: each needs a snapshot booked by an earlier call, so none can be reached in a single exchange with a cold session |

A withheld tool is not a denial. It stays registered, `list_skills` reports it under `outOfPool` as proof that it exists, and a profile switch to `Full Select` - or the `AICB_MCP_TOOLS` override - reaches it.

### Reading the pool

`list_skills` is the authoritative map, not the tool list your agent harness displays. The harness shows only the active pool (54 tools under `Default`) while the registered set is 85; a reference derived from a harness list would lose 31 tools without a warning.

- `list_skills` (or `detail: "lean"`, the default) returns the tool index as bare names in their pool groups, plus the `core`, `facets`, `styles`, `bundles` and `uncatalogued` sections.
- `list_skills(detail: "full")` adds each tool's one-line description. An unknown `detail` value is rejected with the two valid spellings.

## 4.2 The five built-in profiles

| Id | Name | Tools | Shape |
|---|---|---|---|
| `mcp-profile/default` | `Default` | 54 | all nine facets enabled; every facet menu narrowed by the shared 18-tool list; instructions-neutral |
| `mcp-profile/full` | `Full Select` | 72 | all nine facets enabled with their complete menus - the whole lean core |
| `mcp-profile/refactoring-focus` | `Refactoring Focus` | 32 | only the `Refactoring` facet, with a curated menu and its working style switched on |
| `mcp-profile/debugging-focus` | `Debugging Focus` | 32 | only the `Debugging` facet, with a curated menu and its working style switched on |
| `mcp-profile/local` | `Local` | 30 | 17 of the 24 core tools plus 13 extras on the `General` facet; compact tool descriptions |

All five render every facet through the profile-wide `ai-optimized` context template in `YAML` notation, and none of them carries free-text instructions of its own. The two focus profiles send their facet's guidance as standing instructions; `Default`, `Full Select` and `Local` stay instructions-neutral, so they add nothing to what the server already sends. Only `Local` serves compact tool descriptions; the other four serve the full texts.

`Default` is the everyday pool: 24 core tools plus 30 from the nine facet menus, so every kind of work has its tools available without configuration. It is what an unconfigured server delivers.

`Full Select` is the complete lean core: 24 core plus 48 facet-menu tools. It exists so that the narrowing of `Default` never costs you a tool - one profile switch brings back all 18 withheld ones. Choose it when you want flow tracing (`trace_flow`), the two-session comparisons (`diff_review`, `semantic_diff`, `diff_public_contract`), the confidence map (`confidence_map`), or the refactor-prioritization queries.

`Refactoring Focus` enables the `Refactoring` facet only, curated to 8 non-core tools (plus the 24 core = 32), and sends that facet's guidance as the working style. It keeps `list_insights` and its drill-down `get_insight`, `find_dead_code`, `symbol_metrics`, `instantiation_sites`, `resolve_injection`, `find_binding_usages` (the rename and delete sweep in markup that `find_usages` cannot see) and `evaluate_change_set`. It drops:

- `list_insight_producers` - a static meta catalog, not a refactoring step
- `find_by_attribute` - generic attribute search
- `find_by_returns_semantic` - return-role classification
- `find_by_code_traits` - LINQ/reflection/throws audit
- `calls_external` - external-API audit
- `find_structural_twins` - reports similarity, not equivalence; `check_pattern_drift` - rarely called
- `semantic_diff`, `diff_review` - each needs a second live session
- `solution_metrics` - `symbol_metrics` measures the per-symbol effect
- `find_by_side_effects`, `find_by_concurrency_risk`, `find_by_resource_leak`, `find_by_event_subscription`, `find_god_objects`, `find_by_complexity_and_coverage`, `find_unresolved_bindings` - `list_insights` aggregates their findings
- `find_production_dead` - `find_dead_code` is the precise sibling
- `prepare_task` - a task bundle, not a refactoring step
- `find_resource_usages` - the least used of the three markup tools

`Debugging Focus` enables the `Debugging` facet only, curated to 8 non-core tools (plus the core = 32), and sends that facet's guidance as the working style. It keeps the fault-tracing set: `trace_flow`, `find_by_side_effects`, `find_by_event_subscription`, `find_by_code_traits` (its `throws` trait leads to the error path), `instantiation_sites`, `list_insights`, `get_insight` and `resolve_injection`. It drops the meta catalog, the generic name searches (`find_by_attribute`, `find_by_returns_semantic`), the audit and refactor lists (`find_dead_code`, `find_production_dead`, `find_god_objects`, `find_by_complexity_and_coverage`, `solution_metrics`, `symbol_metrics`, `detect_circular_dependencies`, `calls_external`), the three database/history-bound snapshot tools (`save_session`, `compare_with_previous`, `diff_public_contract`), the orientation tools (`architecture_overview`, `describe_api_surface`, `type_dependency_path`, `lifecycle_of`), the concurrency and leak lists whose findings `list_insights` aggregates (`find_by_concurrency_risk`, `find_by_resource_leak`) and the comparison and review tools (`semantic_diff`, `diff_review`, `review_context`, `verify_claim`).

`Local` is for a model whose context window makes every tool definition expensive - typically a local model, or an agent that loads every tool definition into each prompt. It serves 30 of the tools agents call most: navigation, change impact, tests, diagnostics, insights, metrics, dependency injection, side effects and markup fan-in.

- **From the core (17):** `server_info`, `analyze_solution`, `refresh_session`, `get_diagnostics`, `find_symbol`, `symbol_signature`, `find_usages`, `find_implementations`, `find_overrides`, `get_type_hierarchy`, `impact_of_change`, `get_context`, `explain_symbol`, `find_tests_for`, `call_graph`, `batch`, `install_agent_hooks`.
- **Extras (13):** `find_by_side_effects`, `calls_external`, `symbol_metrics`, `find_dead_code`, `instantiation_sites`, `resolve_injection`, `coverage_gaps`, `list_insights`, `get_insight`, `find_unresolved_bindings`, `find_resource_usages`, `find_binding_usages`, `solution_metrics`.
- **Switched off (7 core tools):** `usage_report`, `export_markdown`, `pack_for_task`, `measure`, `list_mcp_profiles`, `list_skills`, `docs`. They stay registered and one profile switch away.

It serves compact tool descriptions (see "The `Tools` tab"), so its tool list is under a fifth of the size of the default profile's: measured on the release build, 30,004 characters against 163,977 for `Default` and 208,285 for `Full Select`. Its server instructions and the agent skills name no tool it withholds, except the DB-entity tools, which the instructions always mark as outside the pool. Pick it on the `MCP Profiles` page, or pin it with `aicb mcp --mcp-profile mcp-profile/local`.

## 4.3 Selecting a profile

### In the GUI

1. Open `MCP Profiles` in the settings tree.
2. Select the profile in the list on the left.
3. Press `Apply as Active` in the footer.

Exactly one profile is active; the `Active` pill in the list marks it. `Save` persists your edits, `Duplicate` (`Ctrl+D`) creates a custom copy as a starting point, `Delete` removes a custom profile permanently and hides a built-in (recoverable with `Restore Built-In`), and `Export as Built-In` shows the profile as a C# snippet (intended for the product's own development; it has no effect on your installation). `Ctrl+N` creates a new profile, `F5` reloads the list.

### At server start (pin)

```
aicb mcp --mcp-profile mcp-profile/full
```

`--mcp-profile <id>` pins the active profile for this server process. The pin is process-local and writes nothing back: a second server process, and the GUI, keep their own active profile. Without the option, the persisted active profile applies. Get the ids from `list_mcp_profiles` or from the profile list in the GUI.

- An unknown id aborts the start, with the valid ids listed on stderr - a typo never silently serves a different profile.
- Hidden custom profiles are rejected as pin targets. They are not listed, so pinning one would be an invisible configuration. A hidden built-in profile still starts: the server runs it and prints a note on how to bring it back with `Show hidden` and `Restore Built-In`, and `list_mcp_profiles` lists it as the active one.
- The pin needs a config DB. The standard database is used automatically unless you pass `--db-path`.

`list_mcp_profiles` still shows the whole catalog, with the pinned profile flagged `isActive` - not the one persisted in the database.

### What a running server follows - and what needs a restart

| Change | When it takes effect |
|---|---|
| A facet's template assignment, and a template or expansion strategy edited in the desktop app | at the next server start: the assignment is resolved per call, but from the profiles and templates the server read at its start. The desktop app's template, expansion-strategy and profile editors say so. |
| Active profile changed in the GUI | at the next server start; until then `server_info` reports it as config drift and asks for a restart |
| Tool set, tool description mode and server instructions of the active profile | at server start - a running server keeps what it read at startup |
| The project's aicb skill files | at the next agent start: the server rewrites them after its first session, the Claude Code session-start hook before the first prompt (see "Keeping the skills in step: `aicb skills sync`") |
| `AICB_MCP_TOOLS` | at server start, resolved once |

Note: the server does not send `tools/list_changed` notifications. A profile change therefore reaches a client's tool list only when the client re-reads it; the server marks its tool list cacheable for 15 minutes with a private cache scope, and that expiry is the only invalidation it offers.

## 4.4 Overriding the tool set

### `AICB_MCP_TOOLS`

This environment variable replaces the profile composition wholesale for the process. It accepts:

| Value | Result |
|---|---|
| `all` | every registered tool - 85 |
| `lean` | the complete lean core - 72, the same set as `Full Select` |
| empty or unset | no environment override; `aicb.mcp.json`, then the active profile (Default: 54), decides |
| `profile,<bundle>` | the tools of the active MCP profile plus that bundle's tools, so `profile,sap-b1` under `Default` serves 55 tools. The tool set still follows the active profile, as without the variable. This is the form to switch on one opt-in bundle; it works from aicb 0.5.610.1 on - aicb 0.5.600.1 reads only `lean,<bundle>`, and `sap-b1` is new in 0.5.610.1. |
| a comma-separated list of bundle names and tool-class names | only the tools of those bundles and classes. The token `lean` in such a list stands for the lean core, and a bundle name from `list_skills` for that bundle's tools, so `lean,model-export` is the 72-tool lean core plus `export_model` and `close_session` (74 tools, not the 54 of `Default` plus two, whatever the profile narrows), and `lean,api-surface` the lean core plus `compare_public_api`. Class names such as `SymbolTools,MemoryTools` keep working; bundle names are the stable spelling for scripts. |
| `methods:<tool>,<tool>,...` | exactly the named tool functions |
| `model-export-only` | an export host: only `export_model`, `refresh_session`, `close_session`, `server_info` and `apply_solution_config`, and no config database (see below) |
| `model-export-live` | the export host's tools plus `get_diagnostics`, `review_context`, `evaluate_change_set`, `explain_symbol` and `find_usages`, also without a config database |

Bundle and class names are matched case-insensitively, and unknown names are ignored. The server names them on stderr at start (`Tool spec token(s) ... matched no tool class or bundle id and were ignored`); a token that is a tool's name is named with its tool class, the spelling the list takes. If the list matches no class at all, the server falls back to the lean core rather than exposing nothing. `model-export-only` and `model-export-live` count only as the whole value; they cannot be combined with other entries.

**The export host sets.** A viewer that runs its own server only to export the structure model starts it with `AICB_MCP_TOOLS=model-export-only`. Such a server uses no config database: it records no tool usage, applies no stored profile or per-solution GUI setting (a `.aicb.json` beside the solution still applies) and rewrites no skill file; an explicit `--db-path` or `--mcp-profile` still uses the database and says so on stderr. What it still writes: the `outputPath` of `export_model`, the `.aicb.json` sidecar that `apply_solution_config` writes (or removes, when the call leaves it holding nothing) when it is called with `domainRulesJson` or `layerRulesJson` alone, the `obj` folders MSBuild's design-time build writes when a solution loads (as a build does), and aicb's design-time build cache in your local application data. On both export host sets a tool answer carries no JSON `null` (a field without a value is left out), `tools/list` lists every schema without `null` types or `null` defaults, and under `model-export-live` the answers of `review_context`, `evaluate_change_set`, `find_usages` and `get_diagnostics` carry the model's `typeId` and `memberId` (`typeIds` and `memberIds` where a name stands for several), so a viewer can map them onto its model. Because the override is meant to be an operator decision, the set is resolved once at start and, except under the `profile` token, does not follow the active profile. A class list *replaces* the profile pool - it is not added to it - so name every class you want.

### `aicb.mcp.json`

The server reads an optional, hand-written config file at `%APPDATA%\AIContextBuilder\aicb.mcp.json` (`<ApplicationData>/AIContextBuilder/aicb.mcp.json` on Linux and macOS). It is read-only for the server: you edit it by hand. All fields are optional.

| Field | Meaning |
|---|---|
| `ToolSpec` | the same tool-set spec `AICB_MCP_TOOLS` accepts |
| `SessionCache.TtlMinutes` | session time-to-live in minutes; default 90 |
| `SessionCache.MaxSessions` | upper bound on concurrently held sessions; default 8 |
| `SessionCache.SweepMinutes` | interval of the background sweep in minutes; default 5 |
| `SessionCache.IdleReleaseMinutes` | idle time after which a session releases its Roslyn solution, in minutes, clamped to 5 to 600; default 30, and it overrides the GUI setting |

A missing file means "no override". A broken file is reported on stderr and the server starts on the defaults instead of failing. Property names are case-insensitive, and comments and trailing commas are tolerated.

### Precedence

```
AICB_MCP_TOOLS  >  aicb.mcp.json  >  the active profile  >  the Default profile's pool
```

When neither the variable nor the file is set, the active profile decides. It is fixed at server start, so an edit in the GUI reaches the server only after a restart (`server_info` reports it as config drift until then). If reading the profile fails (a locked database, for example), the server falls back to the `Default` profile's pool instead of exposing nothing.

A profile begins with the navigation core, but every core tool except `server_info` can be switched off on the `Tools` tab. A heavily narrowed profile can therefore omit `list_mcp_profiles` and `list_skills` - the built-in `Local` does; `server_info` is the one core tool that cannot be switched off and carries a lock instead of a checkbox.

## 4.5 The nine facets

A facet is one kind of work. It is the axis that ties together a context template, a tool menu and a working style, and it is a call parameter, never server state: naming a facet in a call never changes `tools/list`. Every facet id is also the name of its render slot, and a call that names a facet receives that facet's guidance back whether or not the profile switched its style on.

| Facet (`id`) | Title | Guidance | `Next:` hints |
|---|---|---|---|
| `general` | General | Balanced context work: navigate, read and verify with a broad, task-neutral selection. | `find_usages`, `get_context`, `get_diagnostics` |
| `exploration` | Exploration | Understand an unfamiliar codebase before changing it: start from the architecture and the public surface, then drill into specific symbols. | `architecture_overview`, `explain_symbol`, `get_context` |
| `refactoring` | Refactoring | Prioritise structural clarity and dependency direction. Prefer minimal, behaviour-preserving edits; surface coupling/cohesion smells before restructuring. | `impact_of_change`, `evaluate_change_set`, `list_insights` |
| `debugging` | Debugging | Trace control and data flow to the fault. Fix the root cause, not the symptom, with the smallest edit, and reason explicitly about reproduction steps. | `call_graph`, `find_by_side_effects`, `get_diagnostics` |
| `review` | Review | Review a change end-to-end: blast radius, introduced findings and test coverage before it lands. | `review_context`, `find_tests_for`, `evaluate_change_set` |
| `testing` | Testing | Cover behaviour with focused, deterministic unit tests; find the gaps and pin invariants and edge cases. Keep production code and test code clearly separated. | `find_tests_for`, `coverage_gaps`, `prepare_task` |
| `documentation` | Documentation | Explain intent over mechanics. Keep summaries dense and accurate, and document the non-obvious 'why' against the real API surface. | `describe_api_surface`, `explain_symbol`, `symbol_signature` |
| `architecture` | Architecture | Respect Clean/Onion layering: dependencies point inward, and Core/Contracts depend on nothing above them. Surface layer violations, cycles and coupling. | `architecture_overview`, `detect_circular_dependencies`, `resolve_injection` |
| `performance` | Performance | Identify hot paths and complexity hotspots. Avoid unnecessary allocations and LINQ in tight loops, and measure before optimising. | `symbol_metrics`, `list_insights`, `calls_external` |

Each facet has three independent effects:

1. **Context template** - through its render slot (see "Template resolution" below).
2. **Tool menu** - the facet's tools join the profile's tool set when the facet's `Tools` switch is on. Unfolding the facet row lets you fine-tune the individual functions.
3. **Guidance trailer** - when a call names the facet, the answer ends with a block in this form:

```
---
facet:<id> (<Title>): <Guidance>
Next: <tool>, <tool>, <tool>
```

The `Next:` hints name only tools of the `Default` profile's pool. If one of them is not exposed by the active profile (a narrower custom profile, for example), the block is followed by a note that repeats the unreachable names and names both remedies:

```
Not exposed by this server's active tool profile: <names> - a direct call is refused.
Enable this facet's tool menu in your MCP profile (list_mcp_profiles), or set AICB_MCP_TOOLS.
```

The facet block itself stays byte-identical whether or not the style is switched on. `general` is the one facet whose menu is a hand-picked list of 23 tools rather than a group of tool classes; measured, it contributes no tool the other eight facets do not also carry. It stays for two reasons: it is the menu a "General only" profile shows, and it is the default template slot - a call without a facet resolves to `general`.

### The `facet` call parameter

Three tools accept an optional `facet` parameter: `prepare_task`, `pack_for_task` and `export_markdown`. It is stateless and costs nothing; the legacy spelling `slot` is accepted for it as well. For `prepare_task` and `export_markdown`, a call without a facet uses the profile-wide template and a call with a facet selects that facet's template and adds the guidance block. `pack_for_task` always renders its template-free lean bundle; its facet changes only the appended guidance block.

### Template resolution

Each facet resolves its context template through this chain:

```
populated facet slot  >  the profile-wide template  >  the globally active context template
```

In all five built-in profiles the profile-wide template is `ai-optimized` and every other slot is unset, which the editor shows as `(use profile template)`. On the `general` row the unset sentinel reads `(use active context template)`. A template id that no longer resolves falls back gracefully to the `default` context template instead of failing the render.

Note: because every facet inherits the profile-wide template, structural facets such as `Architecture` and `Review` render without the full dependency graphs that a dedicated structural template would carry. If you want those graphs, assign `refactoring` to the `Architecture` and `Review` rows as a slot override.

## 4.6 Styles and bundles

### Guidance styles

Two working styles cut across every kind of work. Each adds its text to the server instructions and never changes the tool set. They live on the `Instructions` tab.

| Id | Title | Guidance |
|---|---|---|
| `async-correctness` | Async / concurrency correctness | Watch for async pitfalls: sync-over-async (.Result/.Wait()), missing CancellationToken, ConfigureAwait(false) in library code, and unobserved exceptions in async void. |
| `security` | Security review | Check for injection, unvalidated input, secret handling and unsafe deserialization. Prefer least privilege and fail-closed defaults. |

The other six working styles are bound to a single facet and live on that facet's row as its `Style` switch - `Refactoring`, `Debugging`, `Architecture`, `Testing`, `Documentation` and `Performance`.

### Opt-in bundles

A bundle groups tools by project type rather than by kind of work. On the `Tools` tab, `Opt-in Tool Bundles` lists the bundles that are not part of the standard pool. There are three: `Public API compatibility` (`api-surface`), whose tool is `compare_public_api`, `Structure model export` (`model-export`), whose tools are `export_model` and `close_session`, and `SAP Business One forms` (`sap-b1`), whose tool is `find_sap_form_items`. Enabling a bundle adds its tools on top of the facet menus, and it works on every composition path, including a profile with no facet selection at all. `AICB_MCP_TOOLS`, if set, overrides the whole composition.

The remaining bundles (`Quality & smells`, `Architecture & structure`, `Change impact & refactoring`, `Tests & coverage`, `UI / XAML markup`) are a legacy discovery grouping. Their tools are all reachable through the navigation core or a facet menu, and their ids have no effect as opt-in entries. `list_skills` therefore shows only the opt-in bundles in its `bundles` section.

## 4.7 The profile editor

The `MCP Profiles` panel is a master-detail editor: the profile list on the left, the selected profile on the right, with five tabs - `Facets`, `Tools`, `Output`, `Session` and `Instructions`. The header edits the profile's name and description. The footer carries the actions described under "In the GUI".

![The MCP profile editor: profiles on the left, the task facets and their tool menus on the right](img/aicb-mcp-facets.png)

### The `Facets` tab

`Task Facets` shows one row per facet, each with two switches, a template picker, a counter and an unfoldable function list:

- `Tools` - adds the facet's tool menu to this profile's `tools/list`. Unfold the row to check or uncheck individual functions.
- `Style` - adds the facet's working style to the server instructions. It is independent of the tools switch and never adds or removes a tool.
- **Template picker** - the context template for this facet. The `general` row sets the profile-wide template (marked with a `Profile template` pill) and reads `(use active context template)` when unset; the other eight rows are exceptions to it and read `(use profile template)` when unset.
- **Counter** - checked versus available tools on the facet's menu, for example `12 / 14`. While `Tools` is off, the counter names the menu size alone, because the facet contributes none of them. The navigation core is never part of this count.
- **Function list** - one checkbox per tool with its description, plus chips naming the tool classes that feed the menu and the other facets that also carry the tool. When your selection deviates from the catalog default, an `Overridden` pill appears next to `Reset to catalog default`.

Each switch governs its own effect alone: a facet can send its working style with its tool menu switched off, and the template needs neither.

### The `Tools` tab

`Navigation Core` lists the core tools in four groups (`Analyze & render`, `Navigate symbols`, `Context bundles`, `Service & discovery`), one checkbox per tool. Unchecking a tool removes it from this profile; `Select all` and `Clear` work per group. `server_info` has no checkbox - it is locked, so a mis-curated profile can always be diagnosed from the client side. The counter next to a group reads "exposed / total" and turns into a warning color while something in the group is switched off.

At five or fewer effective tools the panel shows a warning naming the actual count; the profile still composes, it is simply not worth connecting to.

`Opt-in Tool Bundles` follows, then `Effective tools/list`: the exact tool functions this profile exposes to the server on connect, as a read-only list. It is what the two sections above add up to.

`Tool Descriptions` decides which text the server lists for each tool:

| Setting | What the server serves |
|---|---|
| `Full (default)` | The complete descriptions: every caveat, every parameter detail and the pointers to related tools. |
| `Compact` | A short curated text per tool that keeps its most important caveat, and the first sentence of each parameter text. It names no other tool, because the profile may not expose it. |

The tools and their parameters stay the same in both modes; only the descriptions get shorter. Compact is for an agent that loads every tool definition into its prompt; an agent that loads tool definitions on demand, such as Claude Code, gains little from it. Below the switch, a line estimates what the effective tool list costs in tokens in both modes (`About N tokens with compact descriptions (full: about M). An estimate.`, the selected mode first). The setting is applied at server start: a change needs a restart, and `server_info` reports the pending change as config drift. Of the built-in profiles only `Local` serves compact descriptions.

![The Tools tab: the navigation core in four groups, the opt-in bundles and the effective tools/list](img/mcp-profiles-core.png)

### The `Output` tab

| Setting | Values | Notes |
|---|---|---|
| `Notation` | `Tag` or `YAML (default)` | inner notation of the MCP render (`export_markdown`, `prepare_task`); an explicit `format=` argument on the call wins over the profile default; the `.md` file name is unchanged |
| `Max output tokens` | integer, empty = inherit | floored at 8000; when set it wins over the template budget; precedence: explicit call parameter > MCP profile > template > global |
| `Max overshoot over budget (%)` | integer 0-1000, empty = inherit | how far the template render may exceed the budget before over-budget selected types are dropped; `0` is a hard cap, a large value effectively never drops a selected type; empty inherits the active pipeline profile's percentage |

The token budget and the overshoot tolerance affect the MCP render path only; GUI and CLI exports are unaffected. The token-budgeted single-symbol tools (`get_context`, `pack_for_task`, `explain_symbol`) keep their own transport cap and ignore the overshoot percentage.

![The Output tab: notation, token budget and overshoot tolerance of the MCP render](img/mcp-profiles-output.png)

### The `Session` tab

`Automatic Refresh` decides how the server keeps its analysis in step with the code on disk. All three modes disclose drift - a stale answer carries a note saying how old its graph is; the modes differ in who repairs it.

| Mode | Behavior | Cost |
|---|---|---|
| `Off` | no automatic re-analysis; a drifted session is reported and left alone, and the agent repairs it by calling `refresh_session` | nothing - and it fixes nothing |
| `Reactive` | repair when asked: the drift is noticed as a tool is about to answer, the re-analysis runs first, and the answer comes from the current graph | the caller waits for the re-analysis |
| `Proactive` | repair ahead of the question: a file watcher starts the re-analysis once saving has gone quiet, so the next call usually finds a current graph | the work moves into the background and there is measurably more of it - roughly ten times as many runs, about a third of them never asked about; choose it on a machine with CPU to spare |

All five built-in profiles, and every newly created custom profile, start on `Reactive`. The setting is read once at server start; a change takes effect after restarting the server, and `server_info` reports the pending change. The `AICB_MCP_AUTO_REFRESH` environment variable overrides the mode for a single process. It accepts `off` (also `0`, `false`, `no`), `reactive`, and `proactive` (also `1`, `on`, `true`, `yes`); an unrecognized value is ignored, so a typo cannot switch a mode on.

The `Scope` note on the tab summarizes this: the setting applies to the server started with this profile active, and the environment variable overrides it for one session. See "Sessions and staleness" for the full behavior of the freshness modes.

`Memory Trim` decides when the server gives back the memory an analysis and a burst of tool calls reserved. Once no tool call, load or refresh has run for the chosen time, and at least 256 MB were allocated since the last trim, the server returns that memory to the system - a pause of about a third of a second. The choices are `Default (120 s)`, `Own value` (`Seconds of quiet`, 1 to 86,400) and `Off`. The setting takes effect at the next start of the server with this profile; a running server keeps its value, and `server_info` reports the pending change and shows the value in force in its `Memory trim:` line. `AICB_MEMORY_TRIM_QUIET_MS` (milliseconds) and `AICB_MEMORY_TRIM` override it for one process, with one exception: the delay variable does not switch on a trim the profile switched off - only `AICB_MEMORY_TRIM=1` does. The shared server (`aicb serve`) serves several profiles from one process and uses the default.

![The Session tab: the three automatic-refresh modes with their costs](img/mcp-profiles-session.png)

### The `Instructions` tab

`Guidance Styles` carries the two cross-cutting styles as switches. `Additional custom instructions (optional)` is a free-text box appended after the facet guidance and the checked styles; write only what they do not already say, because a guidance text and a re-worded copy of it both reach the model - only exact duplicates are collapsed.

`Server Instructions` is a read-only preview of exactly what the server sends for this profile, split into three zones:

- `Codex discovery zone - characters 0-511` - self-contained identity and the C# symbol-versus-text switch for Codex before deferred tool loading.
- `Behaviour zone - characters 512-2,047` - the remaining behavior-changing rules and the profile working style inside Claude Code's measured prompt prefix.
- `Post-prefix reference zone - from character 2,048` - reference and discovery material outside that prefix; it is still transported by the server and available to Codex after tool loading.

A delivery cut mark appears when the text runs past the prefix, and the working style is shown on its own as well. The tab also counts how many of the tools the delivered text names this profile actually exposes, and names any that it withholds. None of this is a transport limit: switching on more guidance can push the later blocks past the client's prefix, and the order they compose in decides which ones arrive - facets first in catalog order, then the cross-cutting styles, then the free text.

![Editing the server instructions of an MCP profile](img/aicb-mcp-instructions.png)

### Saving, restoring and the built-in freeze

`Save` (`Ctrl+S`) persists the editor's state to the database. Saving a built-in profile marks its row as overridden, and from that moment the built-in seed leaves the row alone.

Note: this has a lasting effect on `Default`. Its nine facet menus are stored as explicit lists derived from the 18-tool drop list, so the moment you press `Save` on `Default`, today's 54 tool names are frozen into that row and a tool cataloged into a facet by a later version no longer joins it. If you want the shipped default to keep growing with the product, do not save it. `Restore Built-In` clears the override and writes the current code default back; `Duplicate` leaves the built-in untouched and creates a custom copy you can edit freely. Importing a profile file that carries a built-in profile keeps it a built-in: it is stored as an edited built-in, which `Restore Built-In` can reset, not as a custom profile.

## 4.8 Step-by-step

### Switch to the complete tool set

1. Start the server with the pin: `aicb mcp --mcp-profile mcp-profile/full`, or open `MCP Profiles`, select `Full Select` and press `Apply as Active`.
2. Restart the client so it re-reads the tool list and the instructions.
3. Verify with `list_skills`: `inPool.core` plus `inPool.extras` should now total 72, and the 18 withheld tools should appear under `inPool.extras`.

### Create a custom profile

1. Open `MCP Profiles` and press `Ctrl+N` (or select an existing profile and press `Ctrl+D` to start from a copy).
2. Give it a name and description.
3. On the `Facets` tab, switch on the kinds of work you want; unfold a facet to fine-tune its individual tools, and pick a context template per facet if the profile-wide one does not fit.
4. On the `Tools` tab, switch off any core tools you do not want, and enable the `Public API compatibility` bundle if you need `compare_public_api`.
5. On the `Output` tab, choose the notation and, if you need one, a token budget.
6. On the `Session` tab, choose the automatic refresh mode.
7. On the `Instructions` tab, switch on working styles and add free text if needed.
8. Press `Save`, then `Apply as Active`, then restart the server and reconnect the client.
9. Verify with `list_mcp_profiles` - your profile should be flagged `isActive` - and with `list_skills` for the effective pool.

---

[&larr; 3 Sessions and staleness](03-sessions-and-staleness.md) &middot; [Contents](README.md) &middot; [5 Calling tools: conventions, batch and aicb call &rarr;](05-calling-tools-conventions-batch-and-aicb-call.md)
