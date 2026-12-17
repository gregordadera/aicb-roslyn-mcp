[AICB - General Documentation](README.md) &middot; chapter 3 of 12

# 3 Core concepts

This chapter defines the vocabulary the rest of the manual uses. The same words appear in the graphical interface, on the command line and in the answers of the MCP server, so a term you read here is a term you can search for on screen or in a tool answer. Read this chapter first - every other chapter builds on it.

## 3.1 Solution

A **solution** is a Visual Studio solution: the `.sln` file plus all the projects it contains. It is the unit the tool analyzes - without a solution, nothing happens.

You meet the solution in several places:

- In the GUI, on the `Workspace` page (the sidebar entry of the same name in the `Workspace` group). Its left list is headed `Solutions`; each entry is one solution the application knows about.
- In the `Solution Tree` of the Context Builder, which shows the loaded solution's projects and files.
- On the command line: `aicb analyze --solution <path-to-.sln>`, and `aicb call <tool> --sln <path-to-.sln>` for a single tool call.
- In the MCP server: a `sessionId` argument accepts the absolute path of a solution file (`.sln`, `.slnx` or `.slnf`) directly and analyzes it on first use.

Note: the application also stores an entry per solution that carries the profiles assigned to it, its sessions and its snapshots. "The solution" in this manual always means the analyzed project structure, not that stored entry.

## 3.2 Project

A **project** is a `.csproj` inside the solution. An analysis walks every project of the solution.

A project that targets several frameworks (multi-targeting) appears **once per target framework** in the analysis. Most tools present a deduplicated view instead: each type is one entry, and the references made in every target framework count for it. A type or member that only an older target framework declares is found as well, listed under that target framework's project instance. The opt-in `analyzePreferredTfmOnly` narrows this (see "Multi-targeting").

You meet projects as the second level of the `Solution Tree`, in the `PROJECT` section of a context document, and in the `project` field of tool answers.

## 3.3 Namespace, type and member

**Namespace** - the C# namespace a type is declared in. It is part of a type's full name, and it is the axis by which you filter and scope: `Exclude Namespaces` in the settings, a namespace prefix as a tool `scope`, or a namespace pattern in a layer profile.

**Type** - a class, a struct, an interface, a record or an enum.

**Member** - a constituent of a type: a method, a property, a field, an event or a constructor.

The `Solution Tree` shows the physical side of this: the solution, its projects, their folders and their files. Under each C# file the analysis adds the file's types, and under each type its methods, so you can select at any level. The checkbox `Public methods only` hides non-public methods in the tree.

## 3.4 Unit

A **unit** is everything that has an executable body and can therefore be analyzed. That is more than a declared method:

- **Methods** - ordinary method declarations.
- **Accessor units** - every property, indexer or event accessor with a body (`get { … }`, `set => ...`, `init`, `add`, `remove`), plus the getter of an expression-bodied property such as `public int Total => _a + _b;`. An auto-property accessor (`get;` / `set;`) has no body and produces no unit.
- **Constructor units** - one per constructor that executes something: a declared constructor is analyzed as a whole declaration, so calls inside `: base(...)` / `: this(...)` arguments are captured, together with the member initializers it runs. For a constructor that is declared elsewhere - the implicit parameterless constructor, a C# 12 primary constructor, a constructor in another partial file, or the implicit static constructor - only the initializers are analyzed. A struct's default constructor runs no initializer, and a record's copy constructor copies instead.
- **Top-level statements**, **Razor components** and **`.cshtml` views** - analyzed by their own passes. Their calls and type references are recorded with a `... (top-level)` or `... (razor)` source label (a view as `<path>.cshtml (razor)`), so they appear as callers in fan-in answers.

The distinction is not cosmetic: a private method called only from a property setter would have no caller at all if setters were not units, and the dead-code and fan-in answers would be wrong on live code.

You meet units as the counters of tool answers (`methodsScanned` counts the units a scan looked at) and as addressable names: accessor units are named by their accessor (`get_Items`, `set_Items`), constructor units by `.ctor` (`.cctor` for the static constructor).

Note: a partial type is analyzed fragment by fragment. An initializer in one fragment and the constructor that runs it in another yield two units under the same key rather than one merged row.

## 3.5 Analysis

An **analysis** reads the solution's source files with the C# compiler's semantic model (Roslyn) and produces the model this chapter describes: the tree of projects, files, types and members, together with the measured facts and the resolved semantic values.

An analysis runs when you open a solution in the GUI, when you call `aicb analyze`, and when an MCP tool initializes itself from a solution path or refreshes its session.

- Which projects count as test projects is configurable per solution (`Test Profile`); production-focused tools exclude them by default.
- A run that cannot resolve every project's references records that its resolution was incomplete, and the affected tools say so in their answers instead of presenting a short count as a measurement. If you analyze a freshly cloned repository, build it once (or restore its packages) and analyze again to get a complete graph.

## 3.6 The tree

An analysis produces a tree. Each level narrows the one above it:

```
Solution
└─ Project          (one instance per target framework)
   └─ File          (name, path, namespace)
      └─ Type       (class, struct, interface, record, enum, delegate)
         ├─ Method
         ├─ Property
         ├─ Field
         ├─ Event
         └─ Constructor
```

Parameters belong to methods and constructors.

The tree is the backbone of every answer: a scope narrows it (a project, a namespace prefix, a file), and the sections of a context document follow its levels.

## 3.7 Facts

A **fact** is a measured property of a symbol, derived deterministically from the source code. Facts are the hard evidence; the semantic values described in the next section are resolved on top of them.

| Fact | What it records |
|---|---|
| Cyclomatic complexity | McCabe complexity. `0` = not computed because no symbol could be resolved (or from an older snapshot), `1` = linear, higher = more paths. Abstract and extern members without bodies are measured as `1`. |
| Cognitive complexity | How hard the body is to understand (nesting, `else`/`catch`, runs of boolean operators). `0` = linear or without a body and is a valid score, not a sentinel. |
| Lines of code | The lines of the declaration that carry at least one token - signature, attributes and body. Blank lines and comment-only lines are not counted; a line with code and a trailing comment is; a token that spans several lines counts each of them. This is deliberately not the raw line span, because that number grows with every comment and the best-documented method would read as the longest one. `0` = not computed. |
| Side effects | The outside-world contact of the body; see below. |
| Called project methods | The solution methods the body invokes. A creation (`new X(...)`) counts as a call to the solution constructor it binds. |
| Used types | The types the body names. |
| Injected dependencies used | Which constructor-injected dependencies the body actually uses. |
| Created types | The types the body instantiates with `new` (including target-typed `new`). |
| External calls and reads | Which BCL and third-party members the body calls, and which external state it reads (for example `System.DateTime.UtcNow`). |
| Leaked disposables | Disposables created with `new` whose ownership is neither transferred nor disposed - a resource-leak smell. |

Every unit is registered under a stable, fully-qualified lookup key built from namespace, containing type, method name and parameter types. Edges are registered under that key, so overloads, namespaces and generic substitutions stay apart; answers that return callers or callees use these keys.

### Side effects

The vocabulary of side effects is closed and has eight values:

| Token | Meaning |
|---|---|
| `io` | Filesystem and stream access. A `System.IO` type is judged by contact, not by topic: `Path` and `MemoryStream` carry no effect, `File` and `FileStream` do. |
| `network` | HTTP, socket, mail and cloud-storage calls. Addresses and message surfaces (`IPAddress`, HTTP message types) carry no effect; `Dns`, `Sockets`, `HttpClient` and comparable clients do. |
| `database` | Database drivers and ORMs (for example ADO.NET, Entity Framework Core, Dapper, Npgsql, MongoDB, Cosmos). |
| `serialization` | (De)serializer calls (for example `System.Text.Json`, Newtonsoft.Json, `XmlSerializer`, MessagePack, protobuf, YamlDotNet). |
| `logging` | Logger calls (for example `Microsoft.Extensions.Logging`, Serilog, NLog, log4net). |
| `cache` | Calls into an external cache API (for example `Microsoft.Extensions.Caching`, StackExchange.Redis, FusionCache). A cache a type holds in memory is not an outside-world effect and is never classified here. |
| `messaging` | Message-bus and queue clients (for example MassTransit, RabbitMQ, Azure Service Bus, Kafka, NATS, MediatR, Amazon SQS/SNS). |
| `unknown` | An external call that no classification rule matched - an unanalyzable third-party member, reported so the gap is visible instead of reading as pure. |

Effects include the transitive ones, along calls and creations: a method that calls a project method which hits the database is a database method itself, and so is a method that builds an object whose constructor hits the database. The classification judges by **contact, not by topic** - `Path` and `MemoryStream` carry no `io` effect, `File` and `FileStream` do.

You meet the resolved side-effect classification in `find_by_side_effects` (which can also list only pure methods with `purity: pure` or only impure ones with `purity: impure`) and in the quality-profile option `Side-effect concentration (methods mixing 3+ effect categories)`. A context document does not render that resolved classification in `SEMANTICS`: an explicit `<ai>` annotation can appear as `SideEffects` in `AI_TAGS`, and a provenance line can state `verified-absent: sideEffects`.

## 3.8 Semantic axes and provenance

**Semantic axes** are derived values on a type or a method - what a symbol is for, where it belongs, how it behaves. Unlike facts they are not measured; they are *resolved*, and every resolved value carries its origin.

A type carries up to 16 axes, a method up to 8:

| Axis | Applies to |
|---|---|
| `Context`, `Domain`, `Role`, `Layer`, `Priority`, `Complexity`, `SideEffects`, `Stability` | types and methods |
| `Responsibility`, `Pattern`, `DependencyType`, `Determinism`, `DataAccess`, `Interaction`, `Validation`, `ErrorHandling` | types only |

Each axis is resolved through a fixed priority chain:

1. **Fact** - a deterministic value derived from the source. A fact is never overridden by an annotation.
2. **Explicit absence** - the developer declared the axis as none (see the `<ai>` annotation below). The value stays empty and is reported as verified absent.
3. **Explicit value** - a value the developer asserted in an `<ai>` annotation.
4. **Inference** - a heuristic guess, used only when none of the above applies.

**Provenance** is written into the output, so a reader can tell a measured value from an assertion and from a guess. In a full `<SEMANTICS>` block the last line is a `Source:` line:

| Form | Meaning |
|---|---|
| `Source: Resolved` | No per-field provenance was recorded; the marker stands alone. |
| `Source: Inferred`, `Source: Ai`, `Source: Fact` | Every emitted field has the same origin (short form). |
| `Source: Resolved (role=ai, layer=inferred)` | A mixed block: one `field=token` pair per field. |
| `Source: Resolved (role=inferred; verified-absent: context)` | Fields the developer declared absent are listed after `verified-absent:`. |

The tokens are `fact`, `ai`, `inferred` and `verified-absent`. In a compact `<SEMANTICS compact>` block the same information appears as an optional `src:` line, for example `src: role=ai, layer=inferred`; a compact block without a `src:` line is fully inferred.

The context document states the rule for reading these values itself: treat `inferred` values as hints, not ground truth, and do not rely on them where correctness matters.

The same vocabulary is available to queries: `confidence_map` returns the provenance of each semantic field, `coverage_gaps` lists axes that are verified absent, and `assert_absence` checks such a declaration.

## 3.9 The `<ai>` annotation

A developer can override the heuristic for a type or a method by writing an `<ai>` block into its XML documentation comment (`///`). The analysis reads it and uses it as the explicit channel of the resolution above.

Two syntaxes are accepted and may be mixed freely: colon-separated (`role: Repository`) and XML-attribute (`role="Repository"`). Several attributes may share one line.

```csharp
/// <ai
///   role="dto"
///   responsibility="Carries the inputs of a single code-analysis run from the application layer to CodeAnalyzer."
///   layer="Application"
///   stability="Evolving"
/// />
```

Three shapes are recognized: the element form `<ai> … </ai>`, a self-closing block whose attributes run over several lines and end with `/>`, and a single-line `<ai role="..." />`. Inside an element block, a line that merely ends in `/>` is ordinary content.

- Where it can stand: on a method declaration, and on the declaration of a class, struct, interface, record or enum.
- Keys: the axis names listed above (`role`, `layer`, `domain`, `context`, `priority`, `complexity`, `sideEffects`, `stability`, and for types also `responsibility`, `pattern`, `dependencyType`, `determinism`, `dataAccess`, `interaction`, `validation`, `errorHandling`). Keys are matched case-insensitively; an unknown key is ignored.
- Sentinel values: `none`, `null` or `empty` (any capitalization) suppress the inference for that field. The value is never written out as text - the field stays empty and is reported as `verified-absent`.
- `importance` is accepted as a backward-compatible alias for `priority`. The legacy values `important`, `less important` and `nice to have` resolve to `high`, `medium` and `low`.

A second example, in colon syntax, with one axis deliberately switched off:

```csharp
/// <ai>
/// role: Repository
/// stability: Stable
/// sideEffects: none
/// </ai>
```

The result for such a type: `role` and `stability` appear as `ai` in the provenance, `sideEffects` is reported as `verified-absent` and is not inferred.

Values that contain XML entities (`&amp;`, `&lt;`) are decoded in every answer that shows them.

### Code notes: `keep` and `caution`

Two further keys mark code that looks unused on purpose. They are written on a line of their own right above the declaration - a type or any of its members - above or between its XML documentation and its attributes:

```csharp
/// <ai keep="Loaded by name from plugins.json (PluginHost.Load)." />
public sealed class ExcelExportPlugin : IExportPlugin
```

- `keep="reason"` says that the code is kept on purpose and why. The reason should name who or what uses the code.
- `caution="..."` warns before a change. It is read and reported, and it changes no verdict.

The dead-code tools and the unused-code insights still decide without the note and then list the noted code separately as kept, with its reason (see "Dead-code detection"). A `keep` on code that has users again is reported as no longer needed, a `keep` without a reason as incomplete. Notes on indexers, positional record parameters and C# 14 extension members are read as well.

## 3.10 Edges

The analysis records the relationships between symbols as **edges**. These are the kinds you will meet:

| Edge | Direction | Where you meet it |
|---|---|---|
| calls | method → method | `call_graph`, `METHOD_GRAPH` |
| creates | method -> the solution constructor a `new X(...)` binds | `METHOD_GRAPH`, a method's `Calls:` list, `impact_of_change`, `find_tests_for`, `coverage_gaps` |
| called by (fan-in) | method → callers | `find_usages`, `impact_of_change`, `METHOD_USED_BY_GRAPH` |
| operator use | unit -> user-defined operator or conversion (`a == b`, a cast, an implicit conversion) | `find_usages`, `impact_of_change`, `find_tests_for` |
| depends on | type → type | `CLASS_DEPENDENCY_GRAPH`, the efferent-coupling metric (`Ce`) |
| implements | type → interface | `find_implementations`, `INTERFACE_RELATIONS` |
| inherits / overrides | type → base type | `get_type_hierarchy`, `find_overrides` |
| markup references type | view → type | `find_usages`, `find_dead_code` (`kinds: type`) |
| markup binds member | view → member | `find_binding_usages` |
| member access | unit → property, field, event or enum member | `find_usages` |
| markup calls member | view → method | `find_usages` (for example a Blazor event handler referenced only from markup) |
| top-level statements reference | `Program.cs` → type (every type the statements name: `typeof`, type arguments, casts, patterns, declared locals, the types in a called method's signature) | `find_usages`, `impact_of_change`, `find_dead_code` (`kinds: type`) |
| top-level statements create | `Program.cs` -> the type a `new X(...)` there creates | `instantiation_sites`, `lifecycle_of`, the constructor form of `find_usages` (`Type.Type`) |
| assembly attribute | the file that applies `[assembly: ...]` or `[module: ...]` -> attribute type, labeled with the file path and `(assembly)` or `(module)`, for example `src/App/Properties/AssemblyInfo.cs (assembly)` | `find_usages`, `impact_of_change`, `find_dead_code` (`kinds: type`) |

"Markup" covers WPF `.xaml`, Avalonia `.axaml` and Blazor `.razor` files. In a `.razor` file this includes the C# in `@code` blocks and code-block statements, component-parameter values whose parameter is typed and not a `string`, and calls through an injected member (`@inject`, `[Inject]`) or through a field or property of the component itself, which count for the member on that member's type. A type named in an `@code` method signature is a reference; comments and plain text are not.

An MVC or Razor Pages view (`.cshtml`) counts where the Razor source generator compiled it in the analysis: what the view calls, reads or names - an `@attribute [X]` included - is a use, credited to the view file. A type injected with `@inject` in a `_ViewImports.cshtml` is credited to that file once, not to every view below it. A view the generator did not compile - a view compiled only at run time, or one the generator did not run for - is not read; a zero fan-in answer and a dead-code candidate list then name those views (`VIEWS NOT READ: ...`), so a missing user there is not read as "unused".

In a WinUI view, each member an `{x:Bind}` path names - looked up on the page's `x:Class` or on a template's `x:DataType` - has the view as a user. In ASP.NET Web Forms, a page, master page, user control or `Global.asax` credits the class its `Inherits=` directive names, and an `.ashx` handler or `.asmx` service the class its `Class=` directive names (labeled, for example, `About.aspx (webforms)`). A SAP Business One form (`.b1f`, written by B1 Studio) credits its form class, the class marked with `SAPbouiCOM.Framework.FormAttribute`, labeled `<file> (b1f)`; `find_sap_form_items` maps the form's items to the code that reaches them.

Code that source generators write is read for the symbols it uses, so a type or member used only from generated code has a user, labeled with the generated document's path inside the project, ending in ` (generated)`. Generated documents compiled from XAML are left to the markup readers, so a binding is not counted twice, and an element with `x:Name` counts as one user: its view.

An attribute is a type reference wherever it is applied: on a type, a member, a return value, a parameter, a type parameter, or a local function or lambda. A method named by `nameof(...)` in an attribute, or fetched by reflection with `nameof` (for example `GetMethod(nameof(M))`), counts as used; a method that fetches it this way shows up as its user. So does a method looked up by reflection through a local that holds `typeof(T)` or through `MakeGenericType`. A static member named without a qualifier in an attribute argument (through `using static`, or an enclosing or inherited constant) counts its type as used, and objects created inside method bodies and methods passed as delegates count as uses of their types.

The type dependency list is the union of the injection dependencies and the usage dependencies of a type, deduplicated, sorted and with self-references removed. Which member types it names is described under `DEPENDENCIES` in the chapter on the context document.

Note: the type dependency list is built from short type names, so two types with the same simple name in different namespaces are not distinguished there; where a collision occurs, the first one in the stable solution order wins. The circular-dependency check works on fully-qualified names and is not affected.

## 3.11 Fan-in and impact

**Fan-in** is the set of places that name a symbol - the answer to "who calls this?" It is the opposite direction of the call graph.

**Impact** is the transitive closure of the fan-in: everything that would be affected indirectly by a change to the symbol, including consumers that a compiler does not check.

`find_usages` lists the direct mentions, one level, each with the file and the line its declaration starts on. `impact_of_change` returns the closure together with a `risk` level. The risk is calibrated on the production fan-in; callers in test projects are excluded, because exercising a symbol from tests is its designed fan-in and updating those tests is mechanical. On an interface or abstract member or type, the production types that implement it count toward the risk as well, because a signature change breaks them too. When one dependency cycle dominates a high-risk closure, `impact_of_change` lists the cycle's members in `saturation.cycleMembers` (up to 200, with the true count). `impact_of_change` and `call_graph` say when a walk reaches generated documents and stops there (`generatedStops`), and `impact_of_change` says when a source generator writes every declaration of the symbol (`generatedSubject`); these notes change no count and no risk.

Users that share a name - two types called `Startup` in different projects, for example - are listed by `find_usages` as separate items, one per declaration, and the items that would otherwise read alike add `fullName` (for a type) and `project`. A type of the same simple name but another arity or namespace that derives from, holds or creates the queried type is one of its users (a generic `Identity<T1, T2> : Identity`, for example); a reference that names only the type itself is not. `impact_of_change` walks its closure over declarations in the same way, so `transitiveCount` counts one entry per declaration.

A question can name exactly what it means. A parameter list (`Order.Save(int, string)`) selects one overload in `find_usages`, `impact_of_change`, `find_tests_for` and `review_context`; parameter names, `ref`/`out`/`in`/`params` and tuple element names are ignored. A bare member name that several types declare is answered with those types (`namesakes`) and a qualified form to ask instead, and a qualified type name whose simple name another type shares is answered for the named type alone, with a note. Names that differ only in letter case (`Make` and `make`) keep their own users, callers, dependencies and coupling. `find_usages` says for each property and field user whether it reads, writes or both (`access`), and marks a user whose build could not bind the name (`unresolvedReference`) instead of presenting it as certain; an outside type that merely shares a name with yours does not credit your type. `impact_of_change` counts the types whose documentation comments name a method as its direct users, because removing the method breaks those references.

User-defined operators and conversions have a fan-in of their own: `a == b`, a cast and an implicit conversion are uses of the declared operator. The fan-in tools take an operator by its metadata name, such as `op_Equality` or the qualified `Money.op_Implicit`. An operator is also used where the code does not write it: the `operator true` and `false` behind a user-defined `&&` and `||`, the element operators of a tuple comparison, and the conversions applied by `foreach`, a spread, a compound assignment and `??`.

A property or event is credited with the users of the interface member it implements and the base member it overrides (`viaContract`), and a call the compiler binds to an override higher up a chain counts for the overrides below it. For a positional record, `new R(1, 2)`, a target-typed `new(1, 2)`, `this(...)`, `base(...)` and a derived record's base call count as writers of the property each argument sets; positional patterns, deconstructions and `Deconstruct(out ...)` count as its readers.

Indexers and extension members are uses too. Reading or writing an indexer of your own type counts as calling its getter or setter, and `find_usages` on a `Count` or `Length` property lists code that reads it implicitly through `x[^1]`, a range or a list pattern. `find_usages` on a static class that declares C# 14 `extension` blocks lists the types that call those extension members, and files the callers that reach them through a receiver under `viaExtensionMember` in `textualBindingKinds`. Properties and indexers declared in an extension block are found too, with their receiver and readers, and a call through the method the compiler emits for an extension member counts as a use of it (`implementationMethodOnly`).

Note: the `risk` level measures the fan-in, not the semantics of your concrete change. A `high` on a purely additive change is expected and is not a stop signal.

## 3.12 Dead code and cycles

**Dead code** is a symbol that nothing in the analyzed scope names. The scope is what matters: reflection, dependency injection resolved from strings and callers outside the solution are invisible to a static analysis, so a missing fan-in is a place to look, not a proof. The tools report their candidates with that caveat and name what they cannot see.

**Cycle** - a chain of types or namespaces that leads back to itself. The compiler forbids cycles between projects, but it allows cycles between namespaces; `detect_circular_dependencies` reports groups of namespaces that depend on each other and shows an example edge for each link so you can see why the cycle exists.

## 3.13 Layers

A **layer** is an architecture layer such as `Domain`, `Application` or `Infrastructure`. A **Layer Profile** is a named rule set that maps types to layers, and it also defines how strictly a violation is judged (`Advisory` or `Strict`).

You meet layers in the `Layer Profiles` page of the settings, in the `Layer Profile` picker per solution, in the `--layer-profile` option, in the `.aicb.json` sidecar file and in the `LAYER_MAP` section of a context document. The `Layer` semantic axis on a type or a method is the resolved layer of that symbol.

## 3.14 The context document

The **context document** is the product of an export: a Markdown document written for a language model to read, in the **AI-Builder-MD** format. It contains the selected part of the analysis - projects, files, types and methods with their facts and semantic values - organized in named sections such as `SPEC`, `META`, `DOMAIN`, `LAYER_MAP`, `CLASS`, `INTERFACE`, `ENUM` or `QUALITY_FINDINGS`. A `<METHOD>` is a block inside a type section (and becomes an entry under `methods:` in YAML), not a top-level section. A `Source:` line inside a `<SEMANTICS>` block tells the reader where each semantic value came from, and `COMPRESSION_LEGEND` and `PATH_LEGEND` explain the notation of the document itself.

The same content can be written in two notations:

- `Tag` - the established tag markdown, with elements such as `<CLASS>...</CLASS>`.
- `Yaml` - the same information as idiomatic YAML, a lossless re-notation rather than a different selection of content.

`Yaml` is the default. You can change the notation per document: `Document Notation` in the export panel of the GUI, `--format tag|yaml` on the command line, or the `format` parameter of the MCP tool `export_markdown`. The slice tools `get_context`, `explain_symbol`, `pack_for_task` and `prepare_task` do not expose a notation switch. The file always keeps its `.md` name.

You produce a context document with the export in the GUI, with `aicb analyze --output`, with `aicb export`, and with the render tools of the MCP server - `export_markdown` for the whole solution, or a bounded slice such as `get_context`, `explain_symbol` or `pack_for_task` for one symbol's neighborhood.

## 3.15 Sessions and snapshots

### Sessions

A **session** is a named, saved working state of a solution: the selection in the `Solution Tree`, the per-node detail-level overrides, the prompt text and the frozen template. You open it later and continue where you left off. Sessions live in the `Sessions` sub-tab of the `Workspace` area; `Save Session` creates one.

Note: this is not the **MCP session** - the analysis result an MCP server keeps in its process, addressed by a `session_id`. It has no name and no database row, and it is gone when the process ends. Where both could be meant, this manual writes `MCP session`; see "Sessions and staleness".

### Snapshots

A **snapshot** is a frozen analysis result of a solution at a point in time. A run is tied to a snapshot, so a later re-analysis does not act back on completed runs. Snapshots live in the `Snapshots` sub-tab of the `Workspace` page:

- `Create Manual Snapshot` creates a named snapshot you keep.
- `Diff Two Snapshots` compares two snapshots.
- `Max snapshots per solution` limits how many automatic snapshots are kept. One automatic snapshot is written on every fresh analysis; older ones are deleted when the limit is exceeded. Snapshots you created yourself are never deleted and do not count towards the limit.

A snapshot stores the analysis as it was when it was written, including the facts of that moment.

Note: the `Snapshots` sub-tab of the `MCP Usage` page shows imported usage reports, not analysis snapshots. Imported reports sit beside the live data as named sets and are never merged into it.

## 3.16 Insights and severity

An **Insight** is a finding of the built-in code-quality analysis: a place where the tool found something worth mentioning, with a severity, a producer group and locations. You meet insights in the `Insights` tab - its header shows `Insights (N)` while findings are unseen - in the `list_insights` and `get_insight` tools, and in the `QUALITY_FINDINGS` section of a context document.

Note: `Findings` names something else. It is the region of the `Reasoning` panel that shows findings parsed from the language model's answer, not the results of the product's own analysis.

**Severity** has four levels: `Info`, `Ok`, `Warning` and `Critical`. The ordinal value is not a weight; for sorting and scoring the product uses `Critical` = 10, `Warning` = 3, `Info` = 0.5 and `Ok` = 0. On the wire the levels are lowercase tokens: `info`, `ok`, `warning`, `critical`.

**False positive** - a finding that is reported but is not real. The product carries its own taxonomy of them and does not claim that none occur: the analysis tools state their blind spots (see the fan-in, dead-code and markup notes above) rather than presenting every result as complete.

---

[&larr; 2 License, installation and updates](02-license-installation-and-updates.md) &middot; [Contents](README.md) &middot; [4 How the analysis works &rarr;](04-how-the-analysis-works.md)
