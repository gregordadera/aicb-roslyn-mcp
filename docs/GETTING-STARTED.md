# Getting started

This page takes you from nothing to a coding agent that asks `aicb` instead of
grepping, in about five minutes.

## 1. Pick your form

| You want ... | Install | Runs on |
|---|---|---|
| your coding agent (Claude Code, Codex, OpenCode, Cursor, ...) to understand your C# code | the `aicb` .NET tool `aicb-roslyn-mcp` from [nuget.org](https://www.nuget.org/packages/aicb-roslyn-mcp) | Windows, Linux, macOS |
| to decide by hand what a model gets to see, and look at the result | the desktop app from [GitHub Releases](https://github.com/gregordadera/aicb-roslyn-mcp/releases) | Windows |

Both share one analysis engine. The desktop download also contains the CLI, so on
Windows one download covers both.

## 2. Prerequisites

- **To analyze a solution you need MSBuild on the machine** - a .NET SDK or Visual
  Studio. This applies to every form: opening a solution runs its MSBuild design-time
  build, and without MSBuild nothing can be loaded.
- **The .NET tool runs on .NET 10. Installing it needs the .NET 10 SDK**, which also
  provides the MSBuild the analysis uses. Without .NET 10 the tool runs on the next newer .NET on the machine and needs
  that version's SDK; a machine that has only .NET 8 or .NET 9 cannot start it. If it
  reports that MSBuild could not be registered, install the .NET 10 SDK or set
  `DOTNET_ROLL_FORWARD=LatestMajor` (a preview .NET additionally needs
  `DOTNET_ROLL_FORWARD_TO_PRERELEASE=1`). Versions up to 0.5.465.11 needed the .NET 8 SDK.
- The desktop app and the ZIP bring their own .NET runtime, so they need no separate
  .NET runtime; MSBuild (the first point) is still needed to analyze a solution.

### Supported projects

AICB loads C# projects in the SDK project format and, with the requirements below the
table, in the classic .NET Framework project format. SDK-style projects:

| Target | Versions |
|---|---|
| .NET Framework | 4.6.2, 4.7.2, 4.8.1 (SDK-style projects) |
| .NET Standard | 2.0, 2.1 |
| .NET | 6, 8, 9, 10, including Windows targets such as WPF |

- Solutions as `.sln`, `.slnx` or a solution filter `.slnf`.
- A multi-targeted project is loaded once per target framework; see
  [Multi-targeting](manual/general/04-how-the-analysis-works.md#45-multi-targeting)
  for analyzing only the newest one.
- C# up to and including C# 14.
- Packages must be restored, with a .NET SDK or Visual Studio that matches the
  solution's targets.

Projects in the classic, non-SDK project format, still common in older .NET Framework
applications, load since 0.5.500.1 (tested with .NET Framework 4.8). They are built with
the .NET Framework MSBuild, so they need Windows with Visual Studio or the Build Tools
for Visual Studio. Where that is missing, and on Linux and macOS, `get_diagnostics` says
so (`designTimeBuildFailures`); analyze the rest through a solution filter (`.slnf`) that
leaves the classic projects out. The COM references of a classic project resolve on x64
Windows; the first load of such a project can take a minute. One that still does not
resolve is listed by `get_diagnostics`, with the way out.

## 3. Install

**Pick one per machine.** On Windows with the desktop app, install only the desktop
app: it contains the MCP server and CLI too, and one update brings both to the same
version. Everywhere else (Linux, macOS, CI, no desktop app), install only the .NET
tool. With both installed, the installer's `aicb` is the one that runs and
`dotnet tool update` updates a copy nothing starts - so the installer offers to remove
an existing .NET tool (preselected), and `aicb init` warns when it finds two.

### The .NET tool (MCP server + CLI)

```sh
dotnet tool install -g aicb-roslyn-mcp
aicb --version
```

Update later with `dotnet tool update -g aicb-roslyn-mcp`. The package page is
[nuget.org/packages/aicb-roslyn-mcp](https://www.nuget.org/packages/aicb-roslyn-mcp).

Up to 0.5.465.1 the package was called `AIContextBuilder`. An update does not cross that
rename: run `dotnet tool uninstall -g AIContextBuilder` first, then the install above.

Without access to nuget.org (an offline or locked-down machine), the same package is
attached to every [release](https://github.com/gregordadera/aicb-roslyn-mcp/releases/latest):
put the `.nupkg` into an otherwise empty folder and add
`--add-source ./that-folder` to the install command.

### The desktop app (Windows)

From the [latest release](https://github.com/gregordadera/aicb-roslyn-mcp/releases/latest):

- **`AIContextBuilder-Setup-<version>.exe`** - installer. Needs administrator rights.
  The option to put `aicb` on `PATH` is preselected; keep it if you want to use the
  bundled CLI as your MCP server. Consoles, editors and agents that were already open
  see the new `PATH` only after a restart.
- **`AIContextBuilder-<version>-win-x64.zip`** - portable. Unzip anywhere, no
  administrator rights: `gui\aicb-ui.exe` is the desktop app, `cli\aicb.exe` the CLI.
  Uninstall = delete the folder.

The installer and the programs are **code-signed** (publisher: Gregor Dadera; right-click
a file, *Properties*, tab *Digital Signatures*). Windows SmartScreen can still show
*"Windows protected your PC"* for a new release until it has enough download history;
choose *More info -> Run anyway*. The release notes list a SHA-256 checksum for every
file, so you can verify what you downloaded:

```powershell
Get-FileHash .\AIContextBuilder-Setup-<version>.exe -Algorithm SHA256
```

## 4. Wire it into your project

From your project directory:

```sh
aicb init
```

This writes an `.mcp.json` entry and the
[`aicb-csharp-context`](../skills/aicb-csharp-context/SKILL.md) agent skill, and
reports what it did per file. It never overwrites (`--force` does), so running it
again is safe.

Codex and OpenCode do not read `.mcp.json`. If the project has a `.codex/` or
`.opencode/` folder, `aicb init` also registers the server in `.codex/config.toml`
or `opencode.json` and writes the skill to `.agents/skills/`, where both read
skills. To wire one whose folder does not exist yet, name it:
`aicb init --hooks codex` or `aicb init --hooks opencode`. Codex reads a project's
`.codex/config.toml` only once you have trusted the project in Codex.
The Codex entry carries `tool_timeout_sec = 300`: Codex gives up on a tool call after
60 seconds by default, and the first call on a large solution analyzes it.

**Know this before it happens:** if your project has a folder for an agent harness
aicb knows (`.claude/`, `.codex/`, `.opencode/`), or a `CLAUDE.md` for Claude Code,
`aicb init` also installs the **symbol guard** there. The guard *refuses* a `Grep`
search for a C# symbol name and points the agent at the aicb tool that answers it
properly; once the agent has asked aicb about that name (Claude Code), or where aicb
is not available, or when the search targets another solution or no solution at all,
such a grep goes through with a note. Reading a file and a shell
`grep` are never refused - they get at most a reminder. That is what makes the
tools actually get used - and it is the one part of the install that changes what
your agent may do. To skip it: `aicb init --hooks none` (the server is still registered). To remove an installed guard,
delete the aicb entry from `.claude/settings.json`, `.codex/hooks.json` or
`opencode.json`.

### Doing it by hand

The server is started as `aicb mcp` over stdio. For clients that read `.mcp.json`
(Claude Code, among others):

```json
{
  "mcpServers": {
    "aicb": { "command": "aicb", "args": ["mcp"] }
  }
}
```

If you use the ZIP without `PATH`, put the absolute path of `cli\aicb.exe` into
`command`. **Codex and OpenCode do not read `.mcp.json`** - add the same command
(`aicb`, argument `mcp`) to `.codex/config.toml` (a `[mcp_servers.aicb]` table, with
`tool_timeout_sec = 300` for the first analysis) or to
the `mcp` section of `opencode.json`, as described in each client's MCP documentation.

## 5. Check the connection

MCP clients read their server list **at start**. After `aicb init` (or any change to
the configuration), restart the client, then ask your agent:

> Call the MCP tool `server_info` and show me the answer.

`server_info` needs no solution and no MSBuild; if it answers with a version, the
wiring is done.

## 6. Ask your first question

Every tool accepts the **absolute path of your `.sln`** directly as its session - no
separate "analyze" step:

> Who uses `OrderService.Validate`? Use `C:\repo\MyApp\MyApp.sln` as the session.

The first call analyzes the solution, which takes from seconds to a few minutes
depending on its size; later calls reuse the warm session.

| Ask your agent ... | Tool it reaches for |
|---|---|
| Who calls X? | `find_usages` |
| What breaks if I change X? | `impact_of_change` |
| Which tests cover X? | `find_tests_for` |
| Where is this interface implemented? | `find_implementations` |
| What is X and what depends on it? | `explain_symbol` |
| What has side effects / touches the database? | `find_by_side_effects` |
| What is dead? | `find_dead_code` |
| Which compiler errors do I have right now? | `get_diagnostics` |

After editing code: `refresh_session` first, **then** `get_diagnostics` - diagnostics
are computed from the session's snapshot, not from the files on disk. On the shipped
default the server already repairs a drifted session before it answers (auto-refresh
mode **Reactive**), so that call is usually redundant - but it stays correct in every
mode, and answers carry a `staleness` note either way. The three modes and how to
change them: [MCP manual §3.6](manual/mcp/03-sessions-and-staleness.md#36-auto-refresh-off-reactive-proactive).

Save editor buffers before asking: AICB reads files on disk, not unsaved editor
state. Also read the answer's limits before treating an empty or short result as
proof:

| Signal | What it means | What to do |
|---|---|---|
| `staleness` | Saved source differs from the analyzed graph | Refresh when the response is not current |
| `incompleteProjects` or an inconclusive verdict | Project references were not resolved completely | Restore, then `refresh_session`; after a build, `refresh_session(force: true)` |
| `truncated` with `totalFound` | The response contains only a bounded subset | Narrow or paginate the query |
| ambiguous candidates or `mergedNamesakes` | The name did not identify one symbol | Use a qualified type or member name |
| `origin: "Recalled"` | The model was restored from persistent memory without a live workspace | Use `refresh_remembered` for live-only detail and line numbers |

For claims such as "unused", "untested" or "absent", prefer `assert_absence` or
`verify_claim`. They preserve `indeterminate` when the analyzed model cannot prove
the claim.

The server documents itself: the `docs` tool is its built-in manual, `list_skills` the
map of all tools. A generated reference of the default tool set is in
[`TOOLS.md`](TOOLS.md), and the full reference - every tool, plus sessions, profiles,
facets and troubleshooting - is the [MCP server manual](manual/mcp/README.md).

## 7. The desktop app in one minute

1. Start *AI Context Builder*. The start page offers the bundled sample solution
   `ColorMixer.SelectionLab` - a good first run.
2. Open a solution in **Workspace** (`+` or *Open*; `.sln`, `.slnx` and `.slnf` work) and
   let the analysis finish.
3. In the **Context Builder**, tick the types and methods the model should see, choose
   a detail level per node and watch the token estimate.
4. **Create MD** renders the context document. Copy it, save it, or send it to a model
   you configured under *Settings → Model Profiles*. Only three actions contact a
   model: a run like this, a model profile's connection test, and the one-time layer
   and namespace proposal when a new solution is first loaded
   ([details](manual/general/10-data-storage-and-privacy.md#the-llm-calls)).

## 8. Where your data lives

- Settings and the database: `%APPDATA%\AIContextBuilder` on Windows. Install, update
  and uninstall leave it alone - it is your work, not installation state.
- The design-time build cache and, if you use `aicb mcp --shared`, the shared server's
  files: `%LOCALAPPDATA%\AIContextBuilder` on Windows.
- **The desktop app and the MCP server share one database.** A newer version migrates
  it on first start; an older version then refuses to write to it rather than damage
  it. Do not run a newer and an older copy side by side on the same database.

## 9. If something does not work

| Symptom | What to do |
|---|---|
| `MSBuild not found` | Install a .NET SDK (https://dotnet.microsoft.com/download) or Visual Studio, then restart. |
| The aicb tools do not appear in your agent | Restart the client - it reads its server list only at start. Then `server_info`. |
| `Tool '<name>' is not in the active profile` | The default pool is a lean core. `list_mcp_profiles` shows the pools; `aicb mcp --mcp-profile mcp-profile/full` serves the 72-tool Full Select set, and `AICB_MCP_TOOLS=all` adds the remaining opt-in tools. |
| The first question takes long or reports "gave up waiting" | The first analysis is still running. Wait and ask again, or analyze a smaller solution filter (`.slnf`). |
| Freshly written code is reported `not_found` | The session has not seen it yet. `refresh_session`, then ask again. Answers carry a `staleness` note - read it. |
| `Connection closed` | Restart the client so it restarts the server. |

Still stuck? Open an [issue](https://github.com/gregordadera/aicb-roslyn-mcp/issues) with
`aicb --version`, the `server_info` answer and, for the desktop app,
`%APPDATA%\AIContextBuilder\aicb.log`. Questions are welcome in
[Discussions](https://github.com/gregordadera/aicb-roslyn-mcp/discussions). Never attach your
source code.
