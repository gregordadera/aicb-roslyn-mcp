[AICB - General Documentation](README.md) &middot; chapter 9 of 12

# 9 Command-line reference

`aicb` is the command-line interface of AIContextBuilder. It runs the same analysis engine as the desktop application, but writes its result to a file, reports success and failure through exit codes, and can therefore be used from scripts, build servers and other tools. It is also the way to start the MCP server and to invoke a single MCP tool without a client.

The analysis verb `analyze` needs MSBuild on the machine - a .NET SDK or Visual Studio provides it. The other verbs work without it. Self-contained publishing removes the .NET runtime dependency, not the MSBuild one.

## 9.1 Invocation, help and version

```
aicb <verb> [options]
```

| Verb | Purpose |
|---|---|
| `init` | Wire `aicb` into a project for an MCP client: the `.mcp.json` server entry, the agent skills and the symbol guard. |
| `skills sync` | Bring the project's aicb agent skill files in step with the tools its aicb server serves. |
| `analyze` | Run the Roslyn analysis on a solution and write the context document. |
| `export` | Re-render the context document from an existing session database, without a new analysis. |
| `import` | Import a constellation JSON (templates, presets, profiles, app settings) into a database. |
| `list` | List built-in and custom master data. |
| `mcp` | Start the MCP server over stdio. |
| `serve` | Run the shared MCP server that `aicb mcp --shared` connects to. |
| `call` | Invoke exactly one MCP tool once and print its result. |

Every verb accepts `--help` (also `-h` and `-?`), which prints its options and their descriptions. `--version` prints the product version. A mistyped option name produces a suggestion, and arguments can be read from a response file (`@file`) when a command line becomes too long.

Three short option aliases exist: `-s` for `analyze --solution`, `-o` for `--output`, and `-f` for `--file`. They are not registered uniformly across verbs; in particular, `export --solution` has no `-s` alias.

Results are written to standard output; errors, warnings and notes normally go to standard error. One current exception is the multiple-installation warning from `aicb init`, which is written to standard output. Both streams are set to UTF-8 without a byte order mark at startup, so redirected output stays valid UTF-8. `aicb mcp` reserves standard output for the JSON-RPC channel and writes everything else to standard error.

## 9.2 Exit codes

The same convention applies to every verb, and it is the interface a script should key on:

| Code | Meaning |
|---|---|
| `0` | Success. |
| `1` | User error: invalid arguments, missing files, unknown ids. |
| `2` | Runtime error: an unexpected exception, or a partial import. |
| `3` | Cancelled (Ctrl+C). |
| `4` | `migration_failed`: the schema of the session or configuration database could not be migrated. |
| `5` | `msbuild_not_found`: the MSBuild bootstrap failed. |
| `6` | `quality_gate_failed`: `analyze --fail-on` matched. The Markdown is still written. |

| Verb | Codes you can receive |
|---|---|
| `init` | `0`, `1` |
| `skills sync` | `0`, `1` |
| `analyze` | `0` - `6` |
| `export` | `0`, `1`, `2`, `3`, `4` |
| `import` | `0`, `1`, `2`, `3`, `4` |
| `list` | `0`, `1`, `2`, `4` |
| `mcp` | `0`, `1`, `2` |
| `serve` | `0`, `1`, `2` |
| `call` | `0`, `1`, `2`, `3` |

`export`, `import` and `list` never return `5`, because they need no MSBuild. Only `analyze --fail-on` returns `6`, and `init` returns only `0` or `1`.

## 9.3 `aicb init`

Wires `aicb` into a project directory so that an MCP client can find it. It writes three kinds of artifact: the `.mcp.json` server entry, the agent skills under `.claude/skills/`, and the symbol guard together with the harness configuration that loads it - for Claude Code also a `SessionStart` hook that keeps the aicb skill files in step. No Roslyn and no MSBuild are involved - this is the step before any of that. The configuration database is only read, for the MCP profile the skills are written for; it is never created.

| Option | Values | Default | Meaning |
|---|---|---|---|
| `--path <dir>` | directory | current directory | The project directory to wire up. |
| `--force` | flag | off | Overwrite artifacts that are already there. Without it, an existing `aicb` entry, hook or hand-written skill file is left untouched, which is what makes re-running safe; an aicb-written skill file is kept in step with the served tools. For a skill file, `--force` takes over a hand-written copy the way `aicb skills sync --adopt` does. |
| `--skills <context\|all>` | `context` or `all` | `context` | Which agent skills to write. `context` writes the aicb-csharp-context skill only; `all` adds the aicb-code-review and aicb-code-simplifier review pair plus aicb-usage-check and aicb-smoke-test. |
| `--hooks <auto\|none\|all\|claude-code\|codex\|opencode>` | one of the listed values | `auto` | Which agent harnesses get the symbol guard. `auto` installs it for the harnesses already used in this project. |
| `--trace` | flag | off | Also install the agent trace hook (Claude Code only) for the harnesses this run wires: it writes the agent's own tool calls as timeline events into the footprint folder. See below. |

Example:

```sh
cd C:\repo\MyApp
aicb init --skills=all --hooks claude-code
```

Behavior:

- `--hooks` is validated before anything is written. An unknown value is exit `1` with the accepted values listed.
- `--path` must exist; otherwise exit `1`.
- Each artifact is reported as one line: `created`, `updated`, `kept` or `refused`, followed by the path and a short detail. If at least one artifact is refused, `init` reports an error and returns `1`. A refusal always means an existing file that `init` will not risk rewriting - an unusable `.mcp.json`, a harness wiring it cannot read, or a path it may not write - so the fix is yours: repair the file, or point `--path` elsewhere.
- When `--hooks auto` finds no harness marker in the project, no guard is installed, the server is registered in `.mcp.json` only, and the command says so explicitly, together with the way to wire a harness anyway (`--hooks claude-code|codex|opencode`, or `--hooks all`).
- Once a guard is installed it *blocks*: a C# symbol search is refused and redirected to the aicb tools - except inside a test project, where it only adds a note. An existing guard script is kept as it is; `aicb init --force` replaces it with the current version. The output names, per harness, the wiring file whose `aicb` entry removes the guard again. `--hooks none` writes no enforcement on the next run; it does **not** remove an installation that is already there.
- Skills are written to `.claude/skills/`. For Codex and OpenCode - detected, or named with `--hooks` - they are also written to `.agents/skills/`, and the server is registered in `.codex/config.toml` or `opencode.json`, because neither reads the shared `.mcp.json`. `--hooks none` skips only the guard; this registration still happens.
- The skills are written through the same sync as `aicb skills sync`: for the tools the project's server would serve, with a paragraph or table row that names a withheld tool left out, and a skill whose required tool is withheld not written. When that profile cannot be determined (an unresolvable pin, an unreadable configuration database), a warning says so, a missing skill is written unfiltered, and skills aicb already wrote are kept.
- Where the guard is installed for Claude Code, its harness wiring is joined by the hook file `.claude/hooks/aicb-skill-sync.mjs` and a `SessionStart` entry (matcher `startup`) in `.claude/settings.json`. When a Claude Code session starts fresh (not on resume, `/clear` or compaction), it runs `aicb skills sync --auto` and asks Claude Code to reload the skills. Codex and OpenCode get no such hook. A project wired before this hook existed gets it by running `aicb init` (or `install_agent_hooks`) once more.
- With `--trace`, Claude Code also gets the hook file `.claude/hooks/aicb-agent-trace.mjs`, wired in `.claude/settings.json` for the start and end of every tool call, a call the auto mode refused, and the end of a turn. It runs in the background and never delays or fails a tool. It writes one file per agent session into the folder `AICB_FOOTPRINT_DIR` names - in its own environment, else in the project's `aicb` entry - and nothing without such a folder. Per call it writes the tool, file paths, a search pattern, a URL or search query, and a command's description or, where it has none, only the program it starts - never file contents, edit texts, tool answers or command arguments. aicb's own tools are skipped, because the server records them itself. A rerun replaces an older trace script. Codex and OpenCode get no trace hook; their row says so. When the run wires no harness (`--hooks none`), `--trace` writes nothing and says so.
- In your home directory, or in a drive root without `.git`, only `.mcp.json` is written. Every other artifact there would be the user-wide file of its harness (or would reach every project on the drive), so those rows are `refused` with the reason and `init` returns `1`. A drive root that holds `.git` is a repository and is written like any project.
- After writing `.codex/config.toml` the output says that Codex reads it only in a project you have trusted in Codex.
- The Codex entry carries `tool_timeout_sec = 300`: Codex gives up on a tool call after 60 seconds by default, and the first call on a large solution analyzes it, which can take longer. An `aicb` entry that is already there is left as it is; `aicb init --force` rewrites it with the line, or add the line by hand.
- If the folder holds SAP Business One forms (`.b1f`), the output offers the opt-in bundle `sap-b1` (the tool `find_sap_form_items`): for each server list it wired, the `AICB_MCP_TOOLS` setting to add, in that list's syntax, or that the bundle is already enabled. It writes nothing for this.
- If more than one `aicb` installation is found, a warning lists them: every MCP client starts the *first* one on the search path, so updating another one changes nothing a client runs. The warning names how to remove the extra installation.
- The last line is always the same reminder: `Restart or reconnect your MCP client, then call server_info to confirm it took.`

Note: `init` has no preview mode. `--force` is broader than "overwrite what is already there": it also replaces an `aicb` entry that you deliberately pointed at a wrapper script or a debug build, and it rewrites the harness wiring back to its canonical form.

Note: the harness detection on `auto` is deliberately conservative. A `CLAUDE.md` in the project directory counts as evidence of Claude Code. Without one, a Claude Code user whose `.claude/` folder contains only their own `skills/` directory is not detected, because the detection must not read a marker that `init` itself created. The message `No agent harness detected here, so no symbol guard was installed and this run registered the server only in .mcp.json (read by Claude Code).` is not a failure - pass `--hooks claude-code` explicitly.

The concepts behind these artifacts - what the symbol guard does, how the MCP client is wired, and how to remove it - are described in the MCP manual.

## 9.4 `aicb skills sync`

Brings the aicb agent skill files of a project in step with the tools its aicb server serves. The served tools are read from the aicb entry Claude Code would start for the project (its `--mcp-profile` pin, its `--db-path` and `AICB_MCP_TOOLS`), otherwise from the active MCP profile. That entry is looked up in Claude Code's own order: the local scope in `~/.claude.json`, the project's `.mcp.json`, then the user scope; a set `CLAUDE_CONFIG_DIR` is honoured. A skill paragraph or table row that names a tool the profile withholds is left out, and a skill whose required tool is withheld is not written. No server is started and no solution is opened.

| Option | Values | Default | Meaning |
|---|---|---|---|
| `--project <dir>` | directory | the project holding the current directory | The project to sync. Without it, the project is the nearest directory upward that holds `.git` or `.claude`, below your home directory. |
| `--adopt` | flag | off | Take over skill files that are not in sync form: a hand-written copy without the aicb marker is replaced, and an edit inside the aicb part is overwritten. Your notes below the `aicb:user` line are kept. An unchanged copy that an older `aicb init` wrote without the marker is taken over without this flag. |
| `--auto` | flag | off | Run as an automatic caller - this is what the Claude Code `SessionStart` hook runs. Cannot be combined with `--adopt`. |

Example:

```sh
cd C:\repo\MyApp
aicb skills sync
```

Behavior:

- An aicb-written skill file has two parts: the aicb part, between an `aicb:begin` and an `aicb:end` marker, and your part below the `aicb:user` line. A sync rewrites only the aicb part and keeps your part byte for byte.
- A skill file without the aicb marker is yours: it is left alone and reported (`kept`), with the hint that `--adopt` takes it over. The exception is an unchanged skill file that an earlier `aicb init` wrote before it marked its files: that one is taken over automatically (`adopted`), as `--adopt` would. A file edited inside the aicb part is left alone and reported the same way; move the edit below the `aicb:user` line, or pass `--adopt`.
- A missing default skill is created. The opt-in skills, which only `aicb init --skills=all` writes, are kept in step where they exist and never created. An aicb-written skill file that nobody edited and that holds no notes of yours is removed when the served tools no longer include one the skill requires; a file with your own text is kept.
- Each file is reported as one line: `in sync`, `created`, `rewritten`, `adopted`, `removed`, `outdated` (a change a sync would make but this one did not), `kept`, `skipped` or `failed`, followed by its path and a short detail. When something changed, the last line says that the change takes effect at the next agent start.
- It writes even when automatic skill sync is switched off in the desktop app's settings (`Keep agent skill files in sync`); that switch governs only the automatic callers.
- With `--auto`, only files aicb wrote under `.claude/skills/` are rewritten; nothing is created or removed, and a skill file that git tracks is left alone (`skipped`) - the explicit `aicb skills sync` still updates it. It writes nothing, and exits `0`, when automatic skill sync is off, Claude Code's server lists (the project's `.mcp.json`, and the local and user scope of `~/.claude.json`) hold no aicb entry for the project, or that entry starts another command than this `aicb`.
- A skill folder that cannot be listed, or a skill file that a link places outside the project, is not written and is reported as `skipped`; it does not make the command fail. The same holds for `aicb init`. Neither command writes into your home `.claude` folder when a project reaches it through a link, and a home folder reached through a link counts as your home folder; the same holds for `install_agent_hooks`.
- Without a project root (no `.git` or `.claude` above the current directory), or in your home directory or a drive root without `.git`, nothing is written; name the project with `--project`.
- When the configuration database cannot be read, nothing is written: the lines say what a sync against the default profile would do, and the command returns `1`. It also returns `1` when a pin names a profile the server would refuse, or when a file could not be written.

`server_info` shows, per project of the analyzed sessions, whether the aicb skills match the served profile (a `SKILL:` line).

## 9.5 `aicb analyze`

Runs the Roslyn analysis on a solution and writes the context Markdown. Optionally it reuses a stored snapshot instead of analyzing again, writes a snapshot itself, renders through a run template, and enforces a quality gate.

| Option | Alias | Required | Default | Meaning |
|---|---|---|---|---|
| `--solution <path>` | `-s` | yes | - | The `.sln` file to analyze. |
| `--output <path>` | `-o` | yes | - | Exact path of the generated `.md`. Missing parent directories are created. |
| `--session-db <path>` | | no | - | An existing SQLite session database. When its stored fingerprint matches the solution, the stored analysis is reused and the Roslyn run is skipped. |
| `--emit-session-db <path>` | | no | - | Path at which the session database is written after the run. Created if it does not exist. |
| `--force` | | no | off | Bypass the snapshot mode and always run a full Roslyn analysis. |
| `--layer-profile <path>` | | no | role-based heuristic | Path to a layer-mapping profile (JSON). |
| `--run-template <id>` | | no | full default render | Id of a run template (built-in or your own). |
| `--format <tag\|yaml>` | | no | see below | Inner notation of the `.md` file. The file name stays `.md`. |
| `--fail-on <expression>` | | no | no gate | Quality gate; exit `6` when the expression matches. |

Example:

```sh
aicb analyze -s C:/repo/App.sln -o C:/out/app-context.md \
  --emit-session-db C:/out/app.acb \
  --run-template manual-refactoring \
  --format yaml \
  --fail-on "critical>0 OR debt>120min"
```

### What a run prints

On success, standard output carries a small report. Without a stored profile:

```
No layer profile - using role-based heuristic.
Solution analyzed: MyApp
Projects: 12
Wrote context MD: C:\out\app-context.md
Session DB updated: C:\out\app.acb
```

With `--layer-profile`, the first line names the profile that was loaded. With a snapshot hit, the first line becomes `Snapshot hit (file-set hash v2:A1B2C3D4E5F60718); skipping Roslyn analysis.`, and if the emitted database is the one that was read, the last line becomes `Session DB already current; no new snapshot written.` A passing quality gate prints `Quality gate passed (--fail-on "<expression>").`

When the analysis was incomplete, the run also writes `warning:` lines to standard error, after its result lines: for project files whose design-time build reported failures (naming COM references that did not reach the compilation), for load failures that could not be attached to one project, for projects that did not resolve their core references, and for projects without restore output. A warning names up to five projects; the ones about unresolved core references and missing restore output also name the repair - restore and build, `dotnet restore`, or for classic `packages.config` projects the restore that works for them - followed by "analyze again", and the one about failed design-time builds points to `get_diagnostics`; where a snapshot is reused, it says to analyze again with `--force`. The exit code stays `0`. A run that reused a snapshot does not report failed design-time builds.

### Validation, in this order

Path, format and other inputs listed below are checked before the expensive work starts. The `--run-template` id is an exception: it is resolved after analysis, so an unknown id can fail only after the full run:

1. `--solution` is missing or does not exist → `error: solution not found: <path>`, exit `1`.
2. `--output` is missing → exit `1`.
3. `--session-db` or `--emit-session-db` is a directory → exit `1`.
4. `--session-db` is given, `--emit-session-db` is not, and the file does not exist → exit `1`, with a message naming both ways out. Reading from a cache that is not there is treated as a typo rather than silently creating the file.
5. `--output` is a directory → exit `1`.
6. The `--layer-profile` file does not exist, or cannot be read as a layer profile (`error: --layer-profile could not be read: ...`) → exit `1`.
7. `--format` is neither `tag` nor `yaml` (trimmed, case-insensitive) → exit `1`. This is deliberately strict: an unrecognized value would otherwise render the tag notation silently *and* override the format configured on the run template.
8. `--fail-on` was given without an expression (the shape a CI script produces from an unset variable) → exit `1`. An invalid expression is parsed and rejected before the analysis starts.

### The run itself

1. **MSBuild bootstrap.** If MSBuild cannot be registered, the run ends with exit `5`.
2. **Snapshot decision**, only when `--session-db` points to an existing file. The file-set fingerprint of the solution is compared against the fingerprint stored with the latest snapshot. The fingerprint covers the solution's `.cs`, `.csproj`, `.xaml`, `.cshtml`, `.razor`, Web Forms and `.b1f` files, also in the folder of a listed project outside the solution folder, and the solution's own `.aicb.json`, ignoring `bin`, `obj`, `.vs`, `node_modules`, `packages`, `TestResults` and every folder whose name starts with a dot. A snapshot is reused only when it carries an analysis, was produced by a compatible version of the analysis engine (payload schema and analyzer identity), the source files have not changed, the project list of the solution file is the one the snapshot stored, and the exclusion list, layer and test profile and analysis scope configured for the solution are the ones it was analyzed under. A snapshot taken by hand in the desktop application is reused like the automatic one. Because the fingerprint uses file timestamps, a difference is first checked against a content fingerprint - so a branch switch or a save without a content change does not force a re-analysis. On a hit the run prints `Snapshot hit (file-set hash <hash>); skipping Roslyn analysis.` and skips Roslyn. On a miss it says why, for example:
   - `Force flag set; running full Roslyn analysis.`
   - `No usable snapshot in session DB; running full Roslyn analysis.`
   - `Snapshot payload-schema mismatch; running full Roslyn analysis.`
   - `Snapshot analyzer-identity mismatch; running full Roslyn analysis.`
   - `File-set hash drift (current <a>, snapshot <b>); running full Roslyn analysis.`
   - `Snapshot project-list drift (the project list of '<file>' changed since the snapshot was taken); running full Roslyn analysis.` - a project was added to or removed from the solution file since the snapshot.
   - `Snapshot analysis configuration drift (the exclusion list, layer or test profile or analysis scope configured for this solution changed since the snapshot was taken); running full Roslyn analysis.`
3. **Analysis.** Without a snapshot hit, Roslyn analyzes the solution. The layer profile precedence is: explicit `--layer-profile` > the default layer profile configured in the database > the `.aicb.json` file next to the solution > the role-based heuristic. Namespace exclusions from the session database or from the `.aicb.json` file are applied and announced.
4. **Render and write.** The document is written to the exact `--output` path. The output-format precedence is: explicit `--format` > the format configured on the run template > `yaml` on the template-less path. `yaml` is the product default; both notations carry the same content, and the file name stays `.md`.
5. **Emit.** With `--emit-session-db`, the analysis is stored as a snapshot carrying the file-set fingerprint, the project list of the solution file, the payload-schema stamp, the code-metric roll-up and the estimated technical debt with its rating. If the emitted database is the one that was read and the run reused its snapshot, nothing is written.
6. **Quality gate**, only with `--fail-on`, and after the Markdown has been written - a failing gate still leaves you the document.

### What the output tells you about itself

The verb reports on standard error every case in which a flag has no effect or in which a configuration source other than the command line drives the run:

- `--force` without `--session-db` → `note: --force has no effect without --session-db (there is no snapshot to bypass).`
- A snapshot hit on a snapshot that holds no project list, or whose project list could not be compared → a `note:` that a project added to or removed from the solution file since the snapshot is not seen by this hit, ending in `pass --force after such an edit.`
- `--layer-profile` on a snapshot hit → `note: --layer-profile is ignored on a snapshot hit; pass --force to re-analyze with it.` A snapshot that was itself written with a `--layer-profile` of the same rules is reused without this note, and the run uses the profile for the layer map, the findings and the gate.
- A snapshot hit on a snapshot that holds no record of the configuration it was analyzed under (written by the desktop app or an older aicb) → a `note:` that its exclusion list, layer and test profile were not compared with the ones configured now, ending in `pass --force after changing them.`
- A snapshot hit while the `.aicb.json` lies outside the folder the file-set fingerprint covers (a `.slnf` beside a folder it does not walk) and sets `analyzePreferredTfmOnly` or `designTimeBuildPlatform`: `note: the .aicb.json lies outside the folder the file-set hash covers, so this snapshot may have been analyzed under another analysis scope or platform; pass --force to re-analyze with the current one.` Elsewhere an edit of that file misses the snapshot.
- When the `.aicb.json` names `designTimeBuildPlatform`: before the analysis, the platform it sets (a refused value as a warning, one not checked against an unreadable solution file as such).
- Namespace exclusion patterns applied from the session database, or from the `.aicb.json` file next to the solution.
- Analysis limited to the preferred target framework per project.
- A default layer profile configured in the database drives the rendered document and the gate.
- A test profile deviating from the default drives test detection.
- Quality producers that failed and were skipped: `gate counts may be incomplete`.

### The quality gate `--fail-on`

The expression grammar is:

```
expression   := and-expression ( "OR" and-expression )*
and-expression := comparison ( "AND" comparison )*
comparison   := metric operator number [unit]
operator     := > | >= | < | <= | = | == | !=
```

Metric names and operators are case-insensitive. `AND` binds stronger than `OR`, and there are **no parentheses** - an expression such as `(critical>0 OR warning>10) AND debt>60min` is rejected as a user error (exit `1`). The number is an integer; an optional unit suffix such as `min` is accepted and ignored, so `debt>120min` means 120 minutes.

| Metric | Meaning |
|---|---|
| `critical`, `warning`, `info`, `ok` | The insight counts per severity. |
| `debt` | The estimated total remediation effort in minutes. |
| `complexity-max` | The highest cyclomatic complexity of any method. |
| `ce-max` | The highest efferent coupling of any type (its outgoing dependencies). |
| `ca-max` | The highest afferent coupling of any type (its incoming references). |
| `methods` | The number of methods. |
| `types` | The number of types. |

Both sides of an `AND` or `OR` are always evaluated, so a failing combination can name every clause that matched. Only the clauses that actually contributed are reported:

```
quality gate failed: debt>500 (--fail-on "critical>0 AND warning>10 OR debt>500").
```

The profiles the gate uses are resolved, not hard-coded: in the CLI/headless graph the active MCP profile's `TemplateId` is considered first, followed by that context template's quality-profile slot, the application setting, and the built-in default. The layer profile follows the precedence above, and the test profile is the one active in the database. Without a database, or on any failure to read one, the gate safely falls back to the built-in defaults and stays functional.

## 9.6 `aicb export`

Re-renders the context document from a persisted session database, **without** running Roslyn. No MSBuild bootstrap is involved, so exit code `5` is unreachable here.

| Option | Alias | Required | Meaning |
|---|---|---|---|
| `--session-db <path>` | | yes | The database to re-render from. |
| `--output <path>` | `-o` | yes | Exact output path. Missing parent directories are created. |
| `--run-template <id>` | | no | The same template-driven render as `analyze --run-template`. |
| `--solution <name\|path>` | | no | Selects one solution in a database that holds several. |
| `--format <tag\|yaml>` | | no | Same precedence as `analyze`. |

Example:

```sh
aicb export --session-db C:/out/app.acb -o C:/out/app-context.md --solution App
```

A session database - in particular the shared default configuration database that the desktop application fills for every loaded solution - can carry more than one analyzed solution:

- Exactly one analyzed solution → it is rendered.
- None → user error (exit `1`) with a pointer to create one first (`aicb analyze ... --emit-session-db <db>`).
- More than one **without** `--solution` → user error with a listing, never a silent guess.
- `--solution` prefers exact matches: the full canonical path, the solution name (file name without `.sln`), or the file name, all case-insensitive. Only when there is no exact match does it fall back to a case-insensitive substring match on the path - so `App` matches `App` and not also `AppCore`. A selector that matches several entries is an error with the matches listed.

On success it prints:

```
Re-rendered from session DB (no Roslyn): C:\repo\App.sln
Projects: 12
Wrote context MD: C:\out\app-context.md
```

## 9.7 `aicb import`

Imports a constellation JSON - a bundle of templates, presets, profiles and app-settings keys - into a target SQLite database. Three phases: read, preview, apply. No Roslyn and no MSBuild.

| Option | Alias | Required | Default | Meaning |
|---|---|---|---|---|
| `--file <path>` | `-f` | yes | - | The constellation JSON file to import. |
| `--db-path <path>` | | yes | - | The target database: the master-entity/configuration database, explicitly **not** a session snapshot database. Created if it does not exist. |
| `--mode <SkipExisting\|Replace>` | | no | `SkipExisting` | Behavior on id conflicts. `SkipExisting` leaves existing entries untouched; `Replace` overwrites them. Parsed case-insensitively; an empty value counts as `SkipExisting`. |
| `--preview` | | no | off | Dry run: show the preview and write nothing. |

Example:

```sh
aicb import -f C:/share/team-constellation.json --db-path C:/out/app.acb --mode Replace --preview
```

Behavior:

- The per-section preview is printed **always**, with or without `--preview`:
  ```
  Preview for 'Team defaults':
    RunTemplate: new=2, conflicts=1, unchanged=3, skipped-built-in=4
    app-settings keys: 2
  ```
- `--preview` stops after the preview and writes nothing.
- If the file carries app-settings keys, a note on standard error points out that their JSON-backed values can also touch the global app-settings file.
- A JSON `null` on a property that must have a value reads as if the property were absent, so the entry keeps its default; an item whose `id` is `null` is still refused.
- A file whose preview finds a problem - a tag schema field whose source path is not allowed, an item without an id, an app-settings key that is not allowed or does not convert - is refused before anything is written: the error ends with `The preview found N problem(s) in the file, so nothing was imported. Fix them and import the file again.`
- Past the preview the import is **not transactional**. An item that still fails when it is saved is named in a warning, the warnings end by saying how many items were written and stay written, and the exit code becomes `2` so that a script can detect a partial import. A fully successful import prints `Imported into <path>: applied=<n>, skipped=<n>, app-settings-keys=<n>.`

## 9.8 `aicb list`

Lists built-in and custom master data. This verb is read-only; there is no verb that creates, changes or deletes master data.

| Parameter | Required | Meaning |
|---|---|---|
| `kind` (positional) | yes | The master-entity type to list - see the table below. |
| `--json` | no | JSON instead of the table. |
| `--db-path <path>` | no | Source database. Without it, only the built-ins are listed. |

The fourteen kinds (compared case-insensitively):

| Kind | Content |
|---|---|
| `run-templates` | Run templates. |
| `detail-presets` | Detail presets. |
| `model-profiles` | Model profiles. |
| `prompts` | Prompts. |
| `md-profiles` | Markdown profiles. |
| `tag-schemata` | Tag schemata. |
| `test-descriptions` | Test descriptions. |
| `context-templates` | Context templates. |
| `expansion-strategies` | Expansion strategies. |
| `pipeline-profiles` | Pipeline profiles. |
| `quality-profiles` | Quality profiles. |
| `mcp-profiles` | MCP profiles. |
| `test-profiles` | Test profiles. |
| `compression-rules` | Compression rules. |

Examples:

```sh
aicb list run-templates --db-path C:/out/app.acb
aicb list mcp-profiles --json
```

Behavior:

- Without `--db-path`, a throwaway database is created in a temporary directory, migrated and deleted afterwards, so only the built-in entries appear. The table header then says `(built-ins only - pass --db-path to include custom)`.
- `--db-path` must point to an existing file. Unlike `import --db-path`, `list` does not create it.
- The table is one line per entry: two spaces, the id, `  -  `, the name, and the flags in brackets - `built-in` or `custom`, extended by `, overridden` and `, hidden` where they apply. Rows are sorted by id (case-insensitive) so the output is stable and column-aligned. A closing line states the counts, for example `14 entries (9 built-in, 5 custom).`
- `--json` prints a JSON array of objects with the keys `Id`, `Name`, `IsBuiltIn`, `IsOverridden` and `IsHidden`.
- An unknown kind is exit `1` and prints the full list of valid kinds.

## 9.9 `aicb mcp`

Starts the MCP server: Model Context Protocol over stdio JSON-RPC, for Claude Code, Cursor, Cline and other MCP clients. The server concepts - profiles, tool pools, sessions and the agent artifacts - are described in the MCP manual; this section covers the command's options and runtime behavior.

| Option | Required | Default | Meaning |
|---|---|---|---|
| `--db-path <path>` | no | the standard configuration database is resolved automatically | The master/configuration database. With it the server is profile-aware: rendering follows the active MCP profile, the exposed tool set follows its selection, and its skill shapes the server instructions. |
| `--mcp-profile <id>` | no | the profile stored as active in the configuration database | Pins the active MCP profile for this server process only. |
| `--shared` | no | off | Use the shared server: this process only passes its client's messages to the one `aicb serve` process of this user and version, and starts it when none runs. The same as setting `AICB_SHARED=1`. If no shared server can be reached, this process serves alone, as without the switch. |

Example:

```sh
aicb mcp --db-path "%APPDATA%\AIContextBuilder\user-data\aicb.acb" --mcp-profile mcp-profile/full
```

Behavior:

- **Standard output is reserved for the protocol.** Everything this verb prints goes to standard error.
- Without `--db-path`, the standard configuration database - the same one the desktop application uses, `%APPDATA%\AIContextBuilder\user-data\aicb.acb` - is resolved and, on first start, created and migrated. Which database is in effect is always announced on standard error, never silently. If that resolution fails, the server warns and starts without a profile.
- An explicitly given `--db-path` that does not exist is a **warning**, not a silent creation: a typo must not produce a new database. An automatically resolved standard database *is* created on first start.
- A failed schema migration is a warning, and the server starts without a profile.
- `--mcp-profile` is the one rule of this verb that does not fail open. An unknown id, a hidden custom profile, a missing configuration database or file, or a failed migration makes the server **refuse to start** with exit `1`, listing the valid ids on standard error. Serving a different profile than the operator asked for - silently, over stdio, where nobody reads a warning - is the failure this prevents. A built-in profile that was deleted (hidden) in the desktop app is the exception: the server starts on it and prints how to restore it (`Show hidden`, then `Restore Built-In` on the `MCP Profiles` page). The pin is process-local and writes nothing back: a second server or the desktop application keeps its own active profile.
- On a successful profile resolution, the server reports on standard error which profile it serves, whether it was pinned, the effective tool set and whether a skill is attached.
- A failure to register MSBuild is not fatal: a warning is printed, `analyze_solution` and `refresh_session` will fail, and the remaining tools stay usable. When MSBuild had to be taken from a .NET installation outside the default discovery, one `info:` line names it (see "MSBuild registration").
- With `--shared` (or `AICB_SHARED=1`) the process hands its client's messages to the shared server. Its own tool set (`AICB_MCP_TOOLS`), `--mcp-profile`, `--db-path` and footprint folder (`AICB_FOOTPRINT_DIR`) go along and apply to this connection alone, so each connection keeps its own tool set, MCP profile, configuration database and footprint file. When the shared server cannot be used, one `note:` line on standard error says why, and the process continues as a server of its own.
- The server watches two kinds of drift: a configuration drift (a profile edited in the desktop application while this server runs is detected and reported on `server_info`; restart or reconnect the server to load it) and a version drift (this binary compared against the database it read, reported on `server_info`).
- Every MCP tool call is recorded in the `tool_calls` table of the configuration database, fail-open. A server started without a database records nothing, and neither does a server started while `Record MCP tool usage` is switched off in the desktop app's settings.
- After the first session of the project the server was started in, it rewrites the aicb-marked skill files of that project for the tools it serves, once per process: only in the skill folder of the calling client's harness (`.claude/skills/` for Claude Code, `.agents/skills/` for Codex and OpenCode), only files aicb wrote, and it creates and removes none. A solution opened by path from another project is left alone, and with `Keep agent skill files in sync` switched off nothing is written.
- The server has **no** `--solution` option: the solution comes with each tool call, and a `.sln` path passed to a session-taking tool initializes the session on first use.
- One binary serves both current MCP protocol revisions over stdio: `2026-07-28` via `server/discover` (stateless) and `2025-11-25` via the `initialize` handshake. Only stdio is supported - there is no HTTP or SSE transport, so session headers, resumability and OAuth of the newer revision do not apply here.

## 9.10 `aicb serve`

Runs the shared MCP server: one aicb process per user and per aicb version that answers several MCP clients at once and loads each solution once for all of them. Without it, every agent session starts its own `aicb mcp` and analyzes the same solution again; with it, those sessions share one analysis. You normally do not start it yourself: a client's `aicb mcp --shared` reaches it and starts it when none runs.

| Option | Default | Meaning |
|---|---|---|
| `--idle-exit-minutes <n>` | 10 (environment: `AICB_SHARED_IDLE_EXIT_MINUTES`) | Minutes the shared server stays after its last connection ended. |
| `--unclaimed-minutes <n>` | 15 (environment: `AICB_SHARED_UNCLAIMED_MINUTES`) | Minutes a loaded solution is kept once no connection uses it any more. |
| `--background` | off | Start the shared server as a process of its own, print `started <process id>` and return at once. This is what `aicb mcp --shared` does when no server runs. |
| `--status` | off | Say whether a shared server of this version runs, with its process id, address and connections. |
| `--stop` | off | Stop the running shared server of this version instead of starting one. Its clients lose their connection and start a new server on their next start. |

To use it, start the server of each MCP client with `--shared`, for example in `.mcp.json`:

```json
{
  "mcpServers": {
    "aicb": { "command": "aicb", "args": ["mcp", "--shared"] }
  }
}
```

and check it from a console:

```sh
aicb serve --status
```

Behavior:

- **Local only.** The server listens on a local channel of the current user - a named pipe on Windows, a Unix socket elsewhere - and never on the network. Another user, and another aicb version, gets a server of its own.
- **It ends by itself** after its last connection has ended and the idle time has passed. A solution that no connection uses any more is unloaded after the unclaimed time. A client whose process is ended does not take the server from the other clients.
- **Each connection keeps its own setup:** the tool set, the MCP profile, the configuration database and the footprint file come from that client's `aicb mcp --shared` start. Relative paths in tool arguments are read against that client's folder.
- **Everything else belongs to the server:** the automatic-refresh mode (`AICB_MCP_AUTO_REFRESH`), the load wait (`AICB_MCP_LOAD_WAIT_MS`), the memory trim (`AICB_MEMORY_TRIM`, `AICB_MEMORY_TRIM_QUIET_MS`; no MCP profile's setting applies here), the .NET installation it uses (`DOTNET_ROOT`) and `aicb.mcp.json` are read once by the shared server, from the environment of the client that started it, and apply to every connection. To change them, stop the server (`aicb serve --stop`) and start a client with the new values.
- **`close_session` ends only the caller's use** of a solution. While other connections still use it, the answer names them (`otherConnections`) and the solution stays loaded.
- **Its output goes to a log file**, because nobody reads the error output of a background process. `--status` prints the path while a server runs; the files of the shared server sit under `AIContextBuilder\shared` in the user's local application data (on Windows `%LOCALAPPDATA%\AIContextBuilder\shared`). `server_info` names the shared server on a shared connection.
- `--status` returns `0` when no server runs, too; it says so in one line.
- The shared server is tested on Windows.

## 9.11 `aicb call`

Invokes **one** MCP tool exactly once and prints its result. No server, no client, no JSON-RPC handshake. This is useful for validating a tool live after an update, and as a plain shell one-liner. Each call that names a solution is its own process and analyzes the solution again - seconds to minutes on a large one; only the MSBuild load is cached between calls - so for several questions `aicb mcp` is faster, because its session keeps the analysis warm.

| Parameter | Required | Meaning |
|---|---|---|
| `tool` (positional) | yes | The MCP tool name, for example `find_usages`, `server_info` or `batch`. |
| `--sln <path>` | no | An absolute `.sln` path. It is bound to the tool's `sessionId`/`solutionPath` argument and analyzes the solution once (self-init). Omit it for a tool that needs no session, such as `server_info`. |
| `--arg <name=value>` | no, repeatable | One tool argument per occurrence. |
| `--db-path <path>` | no | An optional configuration database. Without it the tool runs database-free. |
| `--batch-budget <tokens>` | no | Only for `batch`: the total token budget its answers share. Default 9000, the MCP default that keeps a batch inside a client's inline result limit. stdout has no such limit, so a script may raise it to receive large answers whole. A batch takes at most 16 queries; more queries need more calls, and each call analyzes the solution again. |

Examples:

```sh
aicb call server_info
aicb call find_usages --sln C:/repo/App.sln --arg symbol=OrderService
aicb call find_by_side_effects --sln C:/repo/App.sln --arg effect=io --arg includeTests=true
aicb call batch --sln C:/repo/App.sln --arg queries='[{"tool":"find_usages","args":{"symbol":"Foo"}}]'
aicb call export_model --sln C:/repo/App.sln --arg outputPath=C:/out/app.model.json
```

The last example writes the structure model of the solution, the same file the opt-in tool `export_model` writes from a running server.

Behavior:

- Each value needs its own `--arg`; a single `--arg` token carries exactly one `name=value` pair. A token without `=`, or with an empty name, is a user error (exit `1`). Repeated names: the last one wins.
- Values are converted to the parameter type: `bool`, `int`, `long`, `double`, enums (case-insensitive) and string arrays. A string array is written as a JSON array or as a comma-separated list. Any other, complex argument is passed as JSON.
- Numbers are read with the invariant culture: `.` is the decimal separator, not `,`. A value such as `0,6` is rejected with a message that names the cause and the fix.
- Windows PowerShell 5.1 strips the double quotes from a native program's arguments, so a JSON value such as the `batch` example above arrives without them. There, write each double quote as `\"` (`--arg 'queries=[{\"tool\":\"find_usages\"}]'`), or run the command from PowerShell 7.3 or later, cmd or bash. When a rejected value looks like JSON with every double quote removed, `aicb call` prints a `hint:` line that says so; the help of `--arg` names the same rule. For a value that holds a space, put `--%` before the first `--arg` there and double-quote the whole argument (PowerShell reads nothing after `--%`).
- Under Windows PowerShell 5.1, redirecting the output with `1> file` writes UTF-16 with a byte order mark, and `Out-File -Encoding utf8` writes a byte order mark too. When a UTF-8 JSON reader follows, redirect under PowerShell 7 or `cmd /c`.
- When the call analyzes a solution first, the load progress is shown on standard error, and Ctrl+C cancels the call while it loads (exit `3`).
- Dispatch is generic over the registered MCP tools, so a tool that was just added is callable as soon as it ships, and **every** tool is reachable - including tools outside the default profile's pool and tools that write, such as `install_agent_hooks`. This is the one place where the profile's tool selection does not restrict you; use it deliberately.
- `--db-path` applies the same configuration as `aicb mcp --db-path`, so database-defaulting tools and the self-init pick up the per-solution configuration of the desktop application, and templates are rendered as the server renders them: `prepare_task` answers `render: template`, and `get_context`, `pack_for_task` and `explain_symbol` read the active MCP profile's token budget.
- The result carries the same session-wide notes as an MCP server answer: the staleness trailer, `NOTHING TO ANALYSE` (`nothingToAnalyse`) and the configuration-database note. A note that an answer cannot take goes to standard error.
- Standard output carries the tool result, so it can be piped or redirected; diagnostics go to standard error.
- An argument name the tool does not take refuses the call with the tool's real parameter list, exit `1`; names are compared without regard to case. Earlier versions ignored such an argument.
- An unknown tool or a missing or invalid argument is reported as the tool's own message, exit `1`. Any other unexpected failure is exit `2`.
- A failure to register MSBuild is only a warning; tools that need no solution still run. An MSBuild taken from a .NET installation outside the default discovery is named in one `note:` line on standard error.

## 9.12 Environment variables

The following variables are read by the shipped product. Set them for the process that starts the server; they do not persist anywhere.

```sh
# Windows (PowerShell)
$env:AICB_MCP_TOOLS = "all"

# Linux / macOS
export AICB_MCP_TOOLS=all
```

| Variable | Values | Default | Effect |
|---|---|---|---|
| `AICB_MCP_TOOLS` | `all`, `lean`, `model-export-only`, `model-export-live`, `profile,<bundle>`, empty, or a selection list | the active MCP profile's tool pool | Assembly-wide tool curation: which tool groups the server exposes. `all` also exposes the opt-in tools (session, memory, DB-entity, API-compatibility and model-export tools) that no profile menu lists: 85 tools. Literal `lean` selects the complete 72-tool lean core. Empty or unset means no override, so the active profile decides (54 tools in the default profile). A selection list is either a comma-separated list of bundle names (as `list_skills` names them) and tool-group names, in which `lean` stands for the lean core - `lean,model-export` adds `export_model` and `close_session` to it, `lean,api-surface` the API-compatibility tools - or the `methods:<tool>,<tool>` form naming individual tools. In a list that holds the token `profile`, the active profile's tools take the place of a fixed set: `profile,sap-b1` serves the profile's tools plus `find_sap_form_items` and still follows the profile (aicb 0.5.610.1 or later; aicb 0.5.600.1 reads only `lean,<bundle>`). Bundle names are the stable spelling for scripts. Unknown group names are ignored and a group list with no matches falls back to the lean core; a `methods:` list is used literally, so unknown names can produce an empty tool set and do not trigger that fallback. An explicit spec is static: it does not change when a profile is switched, except one that holds the token `profile`. A call to a tool of a bundle that is not switched on is refused with the exact way to switch it on. `model-export-only` starts a server for a model viewer with only `export_model`, `refresh_session`, `close_session`, `server_info` and `apply_solution_config`, and without a configuration database: it records no usage, applies no stored profile and rewrites no skill file. `model-export-live` adds `get_diagnostics`, `review_context`, `evaluate_change_set`, `explain_symbol` and `find_usages`. |
| `AICB_MCP_SESSION` | comma-separated `key=value`, keys `ttlMinutes`, `maxSessions`, `sweepMinutes`, `idleReleaseMinutes` | TTL 90 minutes, at most 8 sessions, sweep every 5 minutes, idle release after 30 minutes (5 to 600) | Fine-tuning of the in-memory session cache. The TTL is sliding: every tool access resets the clock. The session limit is the hard memory bound; on overflow the least recently used session is evicted. `idleReleaseMinutes` makes a session that nobody has used for that long release its loaded Roslyn solution and keep its analysis; the next call that needs Roslyn opens the solution again. Invalid or non-positive values are ignored per key, and unset keys keep their default. |
| `AICB_MCP_AUTO_REFRESH` | `Off`/`0`/`false`/`no`, `Reactive`, `Proactive`/`1`/`on`/`true`/`yes` | the active profile's value; profiles the product creates use `Reactive` | Whether a stale MCP session is re-analyzed before a read tool answers, and whether file watchers are armed. `Reactive` repairs a drifted session when a question arrives; `Proactive` additionally watches the solution folder in the background. Missing, empty or unrecognized values mean no override. See "Sessions and staleness" in the MCP manual for the modes. |
| `AICB_MCP_DEBOUNCE_MS` | positive integer (milliseconds) | 15000 (15 seconds) | Debounce of the file watcher in `Proactive` mode: how long the watcher waits for quiet before it refreshes. |
| `AICB_MCP_STALENESS_WINDOW_MS` | positive integer (milliseconds) | 5000 (5 seconds) | Throttle window of the staleness check, so a burst of tool calls does not repeat the directory walk for each one. |
| `AICB_MCP_LOAD_WAIT_MS` | positive integer (milliseconds) | 45000 (45 seconds) | How long a tool call waits at the solution registry's load gate before it is told what is holding it up, instead of blocking. Only the MCP server applies this bound; the desktop application and the other CLI verbs wait without one. A call that initializes its session from a solution path and meets a load of that solution already running joins it and waits like the call that started it; the bound applies to `analyze_solution` and to a wait while no load runs. |
| `AICB_MEMORY_TRIM` | `0`/`off`/`false`, `1`/`on`/`true` | on, unless the MCP profile sets `Off` | The memory trim: the process returns memory an analysis or a burst of tool calls reserved and no longer uses, in a pause of about a third of a second. `0` switches it off in the MCP server and the desktop app; `1` switches it on in an MCP server whose profile sets `Off`. An unrecognized value is ignored. |
| `AICB_MEMORY_TRIM_QUIET_MS` | positive integer (milliseconds) | the MCP profile's delay, else 120000 (120 seconds) | How long the MCP server waits with no tool call, load or refresh running before it gives that memory back, once at least 256 MB were allocated since the last time. It overrides the profile's delay but does not switch on a trim the profile switched off. The shared server uses the default unless this variable sets it. `server_info` ends with a `Memory trim:` line that shows the value in force and where it came from. |
| `AICB_SHARED` | `1`, `true`, `on` or `yes` | off | Makes `aicb mcp` use the shared server, as `aicb mcp --shared` does. |
| `AICB_SHARED_IDLE_EXIT_MINUTES` | positive number (minutes) | 10 | How long the shared server stays after its last connection ended. `aicb serve --idle-exit-minutes` takes precedence. |
| `AICB_SHARED_UNCLAIMED_MINUTES` | positive number (minutes) | 15 | How long the shared server keeps a solution that no connection uses any more. `aicb serve --unclaimed-minutes` takes precedence. |
| `AICB_FOOTPRINT_DIR` | a directory path | unset: nothing is written | Footprints for a viewer that shows what an agent looked at: every aicb process appends one JSON line per tool call that names a symbol to its own file in that folder - the tool, the solution, the revision of the analyzed sources, the structure-model ids of the symbols the call named, and whether it succeeded. `server_info` names the file. Beside it a timeline file (`.events.ndjson`) gets a start line before and an end line after every tool call, also one that names no symbol, with its duration and success; the trace hook of `aicb init --trace` writes the agent's own calls into the same folder. A viewer should open the files with shared write access; on Windows aicb waits briefly for a reader that does not share it, instead of dropping the line at once. |
| `APPDATA` | a directory path | the platform's application-data folder | The root of `%APPDATA%\AIContextBuilder`, from which every settings and database path is derived. An explicitly set value wins on all platforms. On Linux and macOS the same expansion resolves `%VAR%` tokens and converts `\` to `/`. |
| `DOTNET_gcServer` | `0` disables the server garbage collector | server GC is on | The product's builds enable the server garbage collector, and the packed tool carries that setting with it. Setting this variable to `0` turns it off for one process - the environment variable beats the build setting. Use it on a memory-constrained machine. |

### `aicb.mcp.json`

`aicb.mcp.json` is the file-based twin of the two MCP environment variables. It lives in the user configuration directory - `<ApplicationData>/AIContextBuilder/aicb.mcp.json`, on Windows `%APPDATA%\AIContextBuilder\aicb.mcp.json` - and is intended for headless operation without the desktop application.

It is **hand-written and only read**; the server never writes it. Do not confuse it with the `.mcp.json` in your project directory, which `aicb init` writes.

All fields are optional; a field that is not set means "no override". Precedence is: built-in defaults < `aicb.mcp.json` < environment variable. The environment variables remain the quick operator override.

```json
{
  "toolSpec": "all",
  "sessionCache": { "ttlMinutes": 120, "maxSessions": 4 }
}
```

- `toolSpec` uses the same grammar as `AICB_MCP_TOOLS`.
- `sessionCache` accepts `ttlMinutes`, `maxSessions`, `sweepMinutes` and `idleReleaseMinutes`; only set, positive values are applied. `idleReleaseMinutes` is clamped to 5 to 600.
- The file is read fail-open: if it is missing, unreadable or malformed, the server starts on the built-in defaults and logs a warning. That warning is the only thing that distinguishes a broken file from a missing one, so check the server's standard error if a setting appears to have no effect.
- Parsing is case-insensitive and tolerates comments and trailing commas, because the file is written by hand.

## 9.13 Typical headless workflows

### Analyze a solution

```sh
aicb analyze --solution C:/repo/App.sln --output C:/out/app-context.md
```

`--solution` and `--output` are required. All inputs are validated before the analysis starts, so a mistyped path is reported immediately as a user error (exit `1`) rather than after a full run.

### Analyze once, reuse the analysis

Store the analysis in a session database and let later runs reuse it while the source files are unchanged:

```sh
# First run: analyze and store the result
aicb analyze -s C:/repo/App.sln -o C:/out/app-context.md --emit-session-db C:/out/app.acb

# Later runs: reuse the stored analysis when the sources are unchanged
aicb analyze -s C:/repo/App.sln -o C:/out/app-context.md --session-db C:/out/app.acb
```

A run that hits the snapshot prints `Snapshot hit (file-set hash <hash>); skipping Roslyn analysis.` and skips the expensive step. Pass `--force` when you want to re-analyze even though the snapshot matches - for example after passing a different `--layer-profile`, which is ignored on a snapshot hit.

### Re-render without a new analysis

When only the notation or the run template changes, re-render from the stored database:

```sh
aicb export --session-db C:/out/app.acb -o C:/out/app-context.md --format tag
aicb export --session-db C:/out/app.acb -o C:/out/app-context.md --run-template manual-refactoring
```

`export` runs no Roslyn and needs no MSBuild. It renders the most recent snapshot of each analyzed solution in the database.

The shared database of the desktop application can contain several analyzed solutions. Name the one you want:

```sh
aicb export --session-db "%APPDATA%\AIContextBuilder\user-data\aicb.acb" --solution App -o app.md
```

Without `--solution`, a database with more than one analyzed solution is a user error with a listing - the tool never guesses.

### A quality gate in CI

```sh
aicb analyze \
  --solution App.sln \
  --output artifacts/context.md \
  --emit-session-db artifacts/context.acb \
  --fail-on "critical>0 OR debt>120min"
```

The Markdown is written before the gate is evaluated, so a failing gate still leaves you the document for the build artifacts. Only the exit code changes to `6`.

A shell script can distinguish the outcomes precisely:

```sh
aicb analyze -s App.sln -o context.md --fail-on "critical>0 OR debt>120min"
status=$?
case $status in
  0) echo "analysis complete, gate passed" ;;
  6) echo "gate violated - context.md was still written" ;;
  1) echo "bad invocation - fix the arguments" ;;
  5) echo "MSBuild not found on this machine" ;;
  *) echo "aicb failed with exit code $status" ;;
esac
```

The same gate as a GitHub Actions step:

```yaml
- name: Analyze and enforce the quality gate
  run: |
    aicb analyze \
      --solution MyApp.sln \
      --output artifacts/context.md \
      --emit-session-db artifacts/context.acb \
      --fail-on "critical>0 OR debt>120min"

- name: Upload the context document
  if: always()
  uses: actions/upload-artifact@v4
  with:
    name: aicb-context
    path: artifacts/context.md
```

`if: always()` is what makes the second step run even when the gate failed - the document exists in both cases.

The step above assumes that the job has already set up the .NET 10 SDK, installed `aicb` and restored the solution. The composite action at the root of the public repository does those three things and then runs the same command:

```yaml
- name: Analyze and enforce the quality gate
  uses: gregordadera/aicb-roslyn-mcp@main
  with:
    solution: MyApp.sln
    output: artifacts/context.md
    fail-on: "critical>0 OR debt>120min"
    args: --emit-session-db artifacts/context.acb
```

| Input | Default | Meaning |
|---|---|---|
| `solution` | required | The `.sln` file, passed as `--solution`. |
| `output` | `aicb-context.md` | Passed as `--output`. |
| `fail-on` | empty, no gate | Passed as `--fail-on` when not empty. |
| `version` | empty, latest | The version of the `aicb-roslyn-mcp` package to install. |
| `dotnet-version` | `10.0.x` | The SDK set up with `actions/setup-dotnet`; empty uses the SDKs already on the runner. |
| `restore` | `true` | Runs `dotnet restore` on the solution first. |
| `args` | empty | Further `analyze` options, split on whitespace; a value containing a space cannot be passed this way. |

The exit code of `analyze` is passed through unchanged, so a failed gate fails the step with `6`, and the document is written as before - the upload step with `if: always()` works the same way behind the action. The action's outputs are `output` (the path passed in) and `exit-code`, which a workflow that runs the step with `continue-on-error: true` can read to tell a failed gate (`6`) from a broken invocation. The tool is installed into a directory of its own under the runner's temporary folder, not as a global tool, so it does not collide with an `aicb` the workflow installs itself. Pin the action to a commit SHA, or to a release tag that already contains `action.yml`, rather than `@main` when the build depends on it.

### Analyze several solutions in a loop

```sh
for sln in src/*.sln; do
  name=$(basename "$sln" .sln)
  aicb analyze -s "$sln" -o "out/$name.md" --emit-session-db "out/$name.acb" || exit $?
done
```

Each solution gets its own document and its own session database. The exit code is propagated, so the loop stops at the first failure.

### Query the code from a shell

`aicb call` answers a single question without starting a server:

```sh
aicb call find_usages --sln C:/repo/App.sln --arg symbol=OrderService
aicb call get_diagnostics --sln C:/repo/App.sln --arg severityFloor=error
```

The result goes to standard output and can be piped or captured. The command reaches every MCP tool, including ones outside the default tool pool. Each call analyzes the solution again, so for a series of questions start `aicb mcp` instead.

### What the command line does not do

The CLI is the tool for repeating and automating; the desktop application is the tool for choosing and curating. The following exist only in the desktop application and have no CLI equivalent:

- Creating, editing or deleting master data. `aicb list` is read-only; to bring master data in, create it in the application or import a constellation JSON with `aicb import`.
- LLM runs (sending a document to a model) and their results.
- The interactive selection tree, detail levels and section selection, and the prompt context (role, goal, constraints).
- Switching the active database and managing sessions and snapshots interactively.
- Exporting a constellation. Importing one works from both sides; exporting it is only available in the application.

Both sides meet in the database and in the render path: a solution analyzed in the application can be re-rendered with `aicb export`.

---

[&larr; 8 Insights: the code quality catalog](08-insights-the-code-quality-catalog.md) &middot; [Contents](README.md) &middot; [10 Data, storage and privacy &rarr;](10-data-storage-and-privacy.md)
