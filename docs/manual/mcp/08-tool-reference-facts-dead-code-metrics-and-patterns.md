[AICB - MCP Server](README.md) &middot; chapter 8 of 12

# 8 Tool reference: facts, dead code, metrics and patterns

This chapter covers three groups of tools that ask about the analyzed model itself rather than about one symbol's neighborhood:

- deterministic fact queries - side effects, external calls, concurrency risks, resource leaks, event subscriptions, attributes, return roles, code traits, resolved semantics and provenance;
- dead code, namespace cycles and metrics;
- structural patterns and documentation drift.

All nineteen tools are read-only: none of them changes a file, a database or the session, and none of them needs a running GUI. Unless a tool says otherwise, it reads facts that were stored during the analysis, so it also works on a session you recalled from the database. All of them can be dispatched through `batch` and `measure`, as long as the active tool set exposes them.

**Shared conventions**

- `sessionId` accepts either the session id returned by `analyze_solution` or the absolute path of a `.sln`, `.slnx` or `.slnf` file. With a path, the server analyzes the solution on first use.
- `scope` is `"solution"` by default. Any other value is a namespace prefix, matched case-insensitively at a segment boundary: `MyApp.Core` matches `MyApp.Core` and `MyApp.Core.Services`, but not the sibling namespace `MyApp.CoreX`. A type's full name works as well: `MyApp.Orders.Reader` selects that type and its nested types. A prefix that is too deep or misspelled simply matches nothing, and the answer then says so.
- `includeTests` is `false` by default, so test-project units are excluded. Most responses report removals in their own field (`testMatchesFiltered`, `testMethodsFiltered` or `testTypesFiltered`). `detect_circular_dependencies` is the exception: it has no filtered-count field, so cycles that disappear with the test graph are not disclosed separately.
- Capped lists come as an envelope `{ items, count, totalFound, truncated }`: `count` is the length of the delivered list, `totalFound` the true total.
- A leading `note` qualifies an answer that would otherwise be misread - above all a zero. Read it before acting on the numbers.
- Where a `kinds` parameter exists (`find_by_attribute`, `find_dead_code`, `find_production_dead`), a value other than the documented ones is treated as the full superset - never as "nothing".
- The fact queries echo the filter you passed in the response; when you passed none, the field reads `(any)`.
- Committed machine-written files (`*.Designer.cs`, `*.g.cs`) are read for references, but what they declare is never judged: `find_dead_code`, `find_production_dead`, `find_god_objects`, `detect_circular_dependencies` and `check_doc_drift` - like `coverage_gaps`, `find_by_complexity_and_coverage` and the insights - do not report it. The fact queries still list such methods. The same holds for what a source generator declares in the analysis: its uses count, its declarations are never judged.

**Availability.** Nine of the nineteen tools in this chapter belong to the default tool set. The other ten are marked "not part of the default tool set" and need the `Full Select` profile or an `AICB_MCP_TOOLS` override:

```bash
aicb mcp --mcp-profile mcp-profile/full
```

Alternatively, expose them with the `AICB_MCP_TOOLS` environment variable (`all`, or a comma-separated list of tool-class names) before starting the server.

## 8.1 Facts about side effects, external calls, attributes and semantics

Every tool in this group reads stored Roslyn facts, so it works on a recalled session as well as on a live one. `confidence_map` and `find_by_semantics` read the resolved semantic fields; the others read the method and type facts produced by the analysis.

### `find_by_side_effects`

Finds methods by their observable side-effect profile - what they touch in the outside world. Use it to answer "what goes to the database or the network?" and "is this method pure?".

**Availability:** part of the default tool set.

| Parameter | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `sessionId` | string | yes | - | The session id or a solution path. |
| `effect` | string | no | - | Filter to exactly one effect token (case-insensitive). The vocabulary is closed: any other value is rejected with an error that names the token you sent and the eight valid ones. |
| `purity` | string | no | `any` | `any`, `pure` (no detected side effect - a good refactoring and test-isolation signal) or `impure`. Any other value is rejected. |
| `scope` | string | no | `solution` | `solution`, a namespace prefix or a type's full name. |
| `includeTests` | boolean | no | `false` | Include test-project methods. |

The eight effect tokens:

| Token | What it asserts |
|---|---|
| `io` | Filesystem and stream access. A `System.IO` type counts on contact, not on topic: path strings (`Path`), glob matching (`FileSystemName`) and the in-memory streams and readers (`MemoryStream`, `StringReader`, `StringWriter`) carry no effect, while `File`, `Directory`, `FileStream`, `FileInfo`, `StreamReader` and `StreamWriter` do. |
| `network` | HTTP, socket, mail and cloud-storage calls. A `System.Net` type counts on contact, not on topic: addresses, cookie and header containers, credential holders, the HTTP and mail message surfaces and all of `System.Net.Mime` carry no effect, while `Dns`, `Sockets`, `WebClient`, `SmtpClient`, `HttpClient`, `HttpContent` and similar clients do. |
| `database` | Database drivers and ORMs, for example ADO.NET and `System.Data`, EF Core, Dapper, `Microsoft.Data.Sqlite`, Npgsql, MongoDB and Cosmos, and the clients of hosted search stores - Elasticsearch, OpenSearch (low-level client), Algolia and Azure AI Search. Their request builders, queries and response types carry no effect. Calls into `System.Data` itself are judged per member: the ADO.NET interfaces (`IDbConnection`, `IDbCommand`, `IDataReader`, ...), `DataTable.Load`/`DataSet.Load` and the reader reads by column name (`reader.GetString("Name")`) count here; `WriteXml`, `ReadXml`, `WriteXmlSchema`, `ReadXmlSchema` and `InferXmlSchema` with a file name count as `io`; in-memory calls such as `Clone`, `NewRow` and `Select` carry no effect. |
| `serialization` | (De)serializer calls, for example `System.Text.Json`, Newtonsoft.Json, `XmlSerializer`, data contracts, MessagePack, protobuf and YamlDotNet. |
| `logging` | Logger calls, for example `Microsoft.Extensions.Logging`, Serilog, NLog and log4net. |
| `cache` | Calls into an external cache API, for example `Microsoft.Extensions.Caching`, StackExchange.Redis, EasyCaching or FusionCache. A cache a type holds in memory is not an outside-world effect and is never classified here. |
| `messaging` | Message-bus and queue clients, for example MassTransit, RabbitMQ, Azure Service Bus/Event Grid/Queues, Kafka, NATS, MediatR and Amazon SQS/SNS. |
| `unknown` | An external call that no classification rule matched - an unanalyzable third-party member, reported so the gap is visible instead of reading as pure. |

**Response.** `scope`, `note`, `effect`, `purity`, `methodsScanned`, `methodsScannedNote` (on `purity="pure"` only), `matches`, `availableEffects` and `testMatchesFiltered`. Each hit carries the method's `name`, `declaringType`, `namespace` and its `effects` list, and `writes` where it applies: the `io` and `database` effects of the hit for which a known write call was found, in its own body or in a method it calls (for example `File.WriteAllText`, `ExecuteNonQuery`, `SaveChanges`, Dapper's `Execute` and `Insert`, EF Core's `ExecuteUpdate` and `ExecuteDelete`). An effect missing from `writes` is no proof that the method only reads. With an `effect` filter, each hit also says where that effect comes from: `effectSource` is `own-body`, `call` (with `via`, the method it arrives through) or `unrecorded`.

**Notes.**

- Effects are propagated transitively, along calls and creations: a method that calls a project method which hits the database counts as `database`, and so does a method that builds an object whose constructor hits the database. A constructor that chains to such a constructor with `: this(...)` or `: base(...)` carries the effect too. Reading a property inherits its getter's effects and writing it its setter's, in every access form; a method inherits the effects of the solution's indexer accessors it runs; a property or method reached through a solution interface with one implementation inherits that implementation's effects, and a call through an interface member with several implementations inherits the effects all of them share. A production call does not lose its effects because a test fake implements the same interface. A static initializer's effects count for every method that may be the first to run it, while a static constructor that only stores or registers a callback is not charged with that callback's effects; a delegate invocation reads as `unknown`. A hit does not say which of its effects are direct and which inherited.
- With neither `effect` nor `purity`, only impure methods are listed - a bare "all methods" dump has no value.
- The scan set is every method plus every property, indexer and event accessor and every constructor with a body, each as a unit of its own under its metadata name (`get_X`, `set_X`, `.ctor`, `.cctor`). A field or property initializer counts toward the constructor the compiler runs it in. The `purity="pure"` list stays methods-only, because a bodied getter is pure by default and would drown it. A pure answer says so in `methodsScannedNote`: its `methodsScanned` is smaller than that of the impure and unfiltered listings by design, so compare listings by their hits, not by this count.
- **Top-level statements.** On an unscoped query each file of top-level statements is one unit, listed as `<path>/Program.cs (top-level)` with no declaring type and no namespace, beside the methods; `methodsScanned` counts it once. Its effects include what the project methods and constructors it calls reach, and a local function among the statements is part of it. A namespace-scoped query and the `purity="pure"` list stay methods-only; a test project's file is filtered like a test method, and a multi-targeted project's file counts once. On a capped page the top-level rows sort first; `totalFound` and `truncated` say what was cut. On a session recalled from a snapshot stored before these units were recorded, the answer carries `TOP-LEVEL EFFECTS NOT KNOWN`.
- On zero matches, `availableEffects` lists the tokens this scope actually records. An empty `availableEffects` means nothing was recorded in a scope that was scanned; the field is omitted when `methodsScanned` is `0`, and the note then says that nothing was scanned at all.
- `effect` together with `purity="pure"` is rejected: a pure method carries no effect, so the answer would be empty by construction.
- If the analysis run could not resolve some projects' references, a leading note warns that effects propagate along call edges, so methods can read as pure that are not. Cross-check with `get_diagnostics`. Projects without restore output are named in that note too: their package calls, reads and creations record no effect, so a unit in them can read as pure.
- The list is capped at 200.

### `calls_external`

Finds the production methods that call an external (non-solution: BCL or third-party) method whose fully qualified key contains a pattern - the "who calls this external or risky API?" question that `find_usages` cannot answer, because it stays inside the solution. Typical uses: AOT and trimming readiness, security surface, external dependency footprint.

**Availability:** part of the default tool set.

| Parameter | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `sessionId` | string | yes | - | The session id or a solution path. |
| `pattern` | string | yes | - | A case-insensitive substring of the external call key, for example `Process.Start`, `File.`, `Assembly.Load`, `System.Reflection` or `JsonSerializer`. `apiName` is accepted as an alias. A very broad pattern such as `System` is truncated at 200. It is the only search argument; there is no `symbol` parameter. |
| `scope` | string | no | `solution` | `solution`, a namespace prefix or a type's full name. |
| `includeTests` | boolean | no | `false` | Include test-project methods. |

**Response.** `scope`, `note`, `pattern`, `methodsScanned`, `matches` and `testMatchesFiltered`. A hit carries `project` only where two projects compile the same type, so two such rows stay apart. Each hit reports the two kinds apart: `matchedCalls` for invocations and `matchedReads` for external property reads. An invocation executes, while a read only observes ambient state, and an AOT, testability or security verdict differs per kind.

**Notes.**

- Two stored facts back the tool: external method invocations (keys such as `System.IO.File.ReadAllText(string)`) and external property reads (such as `System.DateTime.UtcNow`). The `global::` prefix is stripped before matching and display.
- The scan set includes every property, indexer and event accessor and every constructor with a body as a unit of its own; a member initializer counts toward the constructor that runs it. An expression-bodied getter `=> DateTime.UtcNow` is therefore a read site under its own name.
- On an unscoped query each file of top-level statements is one unit as well, listed as `<path>/Program.cs (top-level)` with no declaring type and no namespace, with its calls and reads split as for a method and a local function among the statements included; `methodsScanned` counts it once. A namespace-scoped query stays methods-only. On a session recalled from a snapshot stored before these units were recorded, the answer carries `TOP-LEVEL EFFECTS NOT KNOWN`.
- The pattern is open vocabulary: an empty result is not a misspelling and there is no suggestion field. Empty is a strong statement but not an absolute one - an external field read (`string.Empty` and other value carriers, deliberately excluded as audit-irrelevant) and a bare `new X()` are not recorded either (`instantiation_sites` finds the creations of a type).
- An empty answer that is only the test filter's doing says so instead of claiming nothing matched, and points you to `includeTests=true`. `testMatchesFiltered` tells you how many matching methods were dropped.
- An extension method call is found under the class that declares it (`Enumerable`, `MemoryExtensions`) as well as under its receiver type, and listed once.
- A leading note appears on any answer, empty or not, when the analysis run failed to resolve some projects' references, or projects have no restore output (named in the note): an unresolved call records no external key at all, so the index is short by ordinary calls.
- The list is capped at 200.

### `find_by_concurrency_risk`

Finds methods with a concurrency or async-safety smell - a deterministic Roslyn anti-pattern that no other tool surfaces.

**Availability:** not part of the default tool set; use the `Full Select` profile or the `AICB_MCP_TOOLS` override.

| Parameter | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `sessionId` | string | yes | - | The session id or a solution path. |
| `risk` | string | no | - | Filter to one token: `sync-over-async` (blocking on a task via `.Result`, `.Wait()` or `.GetAwaiter().GetResult()` - a deadlock risk), `async-void` (an `async void` method that is not an event handler and that no XAML view wires to an event - its exceptions cannot be caught and it cannot be awaited) or `fire-and-forget` (a task-returning call left as a bare statement, its result dropped - unobserved exceptions, lost work). Omit to list every method with any concurrency smell. |
| `scope` | string | no | `solution` | `solution`, a namespace prefix or a type's full name. |
| `includeTests` | boolean | no | `false` | Include test-project methods. |

**Response.** `scope`, `note`, `risk`, `methodsScanned`, `matches`, `availableRisks` and `testMatchesFiltered`. Each hit carries the method's `name`, `declaringType`, `namespace` and its `risks` list.

**Notes.**

- The detection is conservative and semantic: an own `Result` property on a non-task, an `async void` event handler, and an awaited, assigned or returned task are not flagged. An `async void` method that a XAML view wires to an event is not flagged whatever its shape, even when C# also calls it directly; a `{Binding}` target and a handler subscribed only in C# are judged by their shape. Accessors and constructors with a body are scanned as units of their own, so a `sync-over-async` `.Result` inside a getter is found.
- On an unscoped query each file of top-level statements is scanned as a unit too, listed as `<path>/Program.cs (top-level)`.
- The list is inherently small - most methods carry no smell. Omit `risk` to see all of them.
- Read `testMatchesFiltered` before concluding that a token is wrong: a filtered zero arrives next to an `availableRisks` list that does not contain the queried token, which reads like a misspelled token although the token was right and only its carriers were test code. A blocking `.Result` deadlocks a test run exactly as it does production code.
- On zero matches, `availableRisks` lists the tokens present in scope; an empty list means none was recorded in a scope that was scanned (the field is omitted when nothing matched the scope).
- The list is capped at 200.

### `find_by_resource_leak`

Finds methods that leak a disposable - an `IDisposable` or `IAsyncDisposable` created with `new` whose ownership is neither transferred nor released, such as an unclosed file, socket or database handle.

**Availability:** not part of the default tool set; use the `Full Select` profile or the `AICB_MCP_TOOLS` override.

| Parameter | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `sessionId` | string | yes | - | The session id or a solution path. |
| `disposableType` | string | no | - | Filter to methods leaking this type (case-insensitive simple name, for example `FileStream` or `SqlConnection`). A bare name, `Pool`1` or `Pool<>` matches every construction of a generic type; a form with type arguments (`Pool<int>`, `Pool<T>`) only that construction. Omit to list methods leaking any disposable. |
| `scope` | string | no | `solution` | `solution`, a namespace prefix or a type's full name. |
| `includeTests` | boolean | no | `false` | Include test-project methods. |

**Response.** `scope`, `note`, `disposableType`, `methodsScanned`, `disposableCreationsChecked`, `disposableFactoryReturnsNotChecked`, `factoryReturnTypes` (the top 10), `factoryReturnTypeCount` (how many distinct factory-return types there are; omitted at 0), `matches`, `availableDisposableTypes` and `testMatchesFiltered`. Each hit carries the method's `name`, `declaringType`, `namespace` and its `leakedTypes`.

**Notes.**

- Only the two unambiguous drops are reported: a bare `new X();` statement, whose result is immediately discarded, and `var x = new X();` where the local is never referenced again. Everything that transfers or keeps ownership is not flagged: a `using` statement or declaration, `return new X()`, a field or property assignment, a constructor or method argument (`new StreamReader(stream)`), a fluent `new X().Do()`, or a local that is used or disposed later.
- Constructors and accessors with a body are scanned as units of their own, so a constructor that drops a `new FileStream(...)` is found. On an unscoped query each file of top-level statements is a unit too, listed as `<path>/Program.cs (top-level)`.
- `disposableCreationsChecked` is the denominator of the whole answer: the disposable creations (leaked or not) the two rules were applied to. A zero therefore reads as "0 leaks among N creations checked". **0 of 0** means nothing was looked at - either no creation in scope, or the run could not resolve the created types, because disposable-ness is a semantic verdict and an unresolved type counts in neither number. Check `get_diagnostics` for the scope.
- `disposableFactoryReturnsNotChecked` with `factoryReturnTypes` counts and names the disposables the same units obtained without `new` (a factory call or an awaited result; tasks are excluded). They are counted but not judged, because a factory does not always hand over ownership. A dropped `MSBuildWorkspace.Create()` or `Process.Start()` hides there; read those units by hand.
- On a zero with a `disposableType` filter, `availableDisposableTypes` lists the leaked types actually present in scope - read that empty filtered result as "no such leaked type in production", not as "no leaks", and use `testMatchesFiltered` to see whether the filter is the reason. On an unfiltered zero the list is empty by construction, because every leaked type would have matched; there the denominator carries the information.
- A `using` inside a lambda that initializes a local is not reported.
- If the analysis run could not resolve some projects' references, a leading note says that both the leak list and the denominator are short by ordinary creations, and that a zero should be treated as unmeasured. Projects without restore output are named in that note too, with what is missing (package disposables from the leak list and the counts). A green `get_diagnostics.incompleteProjects` does not settle this: that check only asks whether core references bind, while facts degrade per assembly.
- The list is capped at 200.

### `find_by_event_subscription`

Finds the types that subscribe to a C# event - a `+=` whose left-hand side is an event - anywhere in the type: constructor, method, property accessor or lambda. Event handlers are most often wired in a constructor, and this whole-type walk captures that pattern, which a per-method view misses.

**Availability:** part of the default tool set.

| Parameter | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `sessionId` | string | yes | - | The session id or a solution path. |
| `eventName` | string | no | - | Filter to types subscribing to this event. Matched by the event name (`Click`) or the qualified key `DeclaringType.EventName` (`Button.Click`), case-insensitively. Omit to list every type with any subscription. |
| `scope` | string | no | `solution` | `solution`, a namespace prefix or a type's full name. |
| `includeTests` | boolean | no | `false` | Include test-project types. |

**Response.** `scope`, `note`, `event`, `typesScanned`, `subscriptionSitesChecked`, `subscriptionSitesUnresolved`, `matches`, `availableEvents` and `testMatchesFiltered`. Each hit carries the subscribing type's `name`, `namespace`, the `events` it subscribes to, `unreleased` and, where the type's views wire handlers in XAML, `markupWires` (handler, view count, views; a handler of any delegate shape, never a method that is only a `{Binding}` target). A partial type is one row with the events of all its declarations; `files` lists the subscribing files when there are several. Rows that would read alike add `fullName` (two types of one name, such as `Foo` and `Foo<T>`) or `project` (the same type compiled in two projects, as with a linked file). `typesScanned` counts types, a partial type once.

**Notes.**

- Only a resolved event left-hand side counts. A `+=` on an `int`, a `string` or a delegate field (delegate combination, not an event) is skipped.
- `unreleased` lists each subscription that no `-=` of the type removes (`Event <- Handler`). A `-=` counts for the same event and handler on any receiver, or, for a held delegate, on its publisher; a lambda subscription never matches and is always listed; a remove accessor's `-= value` does not release a handler the type wired itself. An empty list means every subscription has a matching `-=`, a missing list means not measured. It is a place to look, not a proven leak. A partial type's subscription counts once, and an Avalonia named element is the type's own publisher. XAML-wired handlers (`markupWires`) owe no `-=` and are never `unreleased`.
- `subscriptionSitesChecked` is the number of `+=` sites the rule was applied to across the scanned units, and `subscriptionSitesUnresolved` how many of them had a left-hand side whose type did not resolve and were therefore not judged at all. The pair separates three different zeros: `0 of 0` (nothing to see), `0 of 7, 0 unresolved` (seven `+=` on non-events - a real absence) and `0 of 7, 7 unresolved` (an unmeasured scope). The unresolved-site case is flagged by the pair itself. A named event whose scope records no subscription at all also carries a did-you-mean note, and a scope with nothing scanned carries a separate "nothing scanned" note.
- The unresolved count is `0` on any solution whose types resolve, and it is not implied by `incompleteProjects`: that check only asks whether core references bind, so a project that resolves `System.Object` and fails on one framework or NuGet assembly loses every fact typed by it while still looking healthy. Use `get_diagnostics` to name the projects, then restore or rebuild, refresh the session and run again.
- Read `testMatchesFiltered` first when a named event comes back empty: a filtered zero arrives beside an `availableEvents` list that does not contain the queried name, which reads like a wrong name although the name was right and only its subscribers were tests.
- On zero matches, `availableEvents` lists the subscribed event keys present in scope. An empty list means no subscription was recorded in a scope that was scanned - read that as unmeasured, not as an absence, because recognition needs a resolved left-hand side.
- The list is capped at 200.

### `find_by_attribute`

Finds symbols that carry a given attribute - the cross-cutting query that a name search cannot do. Use it for `[Obsolete]`, `[ApiController]`, `[Authorize]`, test attributes and similar.

**Availability:** part of the default tool set.

| Parameter | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `sessionId` | string | yes | - | The session id or a solution path. |
| `attribute` | string | yes | - | The attribute to find, for example `Obsolete`, `ApiController` or `Fact`. `attributeName` is accepted as an alias. |
| `kinds` | string | no | `all` | `all` (types + methods + properties + fields), `type`, `method`, `property` or `field`. |
| `scope` | string | no | `solution` | `solution`, a namespace prefix or a type's full name. |

**Response.** `scope`, `attribute`, `kinds`, `symbolsScanned` and `matches`. Each hit carries its `kind`, `name`, `declaringType`, `namespace` and the raw stored `attributes` list, so you see the ground truth. On the type axis a partial type is one row (its attribute lists combined) and is counted once in `symbolsScanned`; type rows that would read alike add `fullName` (`Foo` and `Foo<T>`) or `project` (the twin rows of a linked file), and member rows that would read alike - overloads, members of nested or generic namesakes - add `declaringTypeFullName` and `signature`.

**Notes.**

- The attribute name is matched format-independently: the last name segment, with an optional `Attribute` suffix stripped, case-insensitively. `Obsolete`, `ObsoleteAttribute` and `System.ObsoleteAttribute` all match the same symbols. This reconciles the two storage formats - types store the fully qualified attribute class, methods, properties and fields store the source syntax.
- The `method` axis includes constructors and accessors with a body (named `.ctor`, `get_X`, `set_X`), so a `[JsonConstructor]` or an `[Obsolete]` setter is found. Member scanning surfaces a member-level attribute such as a CommunityToolkit `[ObservableProperty]` on a backing field or a partial property, or a `[JsonProperty]`, which a type- and method-only scan misses.
- This tool has no test filter: it scans the whole scope, test projects included.
- An unrecognized `kinds` value behaves like `all`.
- The list is capped at 200.

### `find_by_returns_semantic`

Finds methods by their inferred return role - what kind of operation the method is, derived deterministically from its signature. Useful for naming, decomposition and test-pattern reasoning: "list all the predicates", "which methods are factories?".

**Availability:** not part of the default tool set; use the `Full Select` profile or the `AICB_MCP_TOOLS` override.

| Parameter | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `sessionId` | string | yes | - | The session id or a solution path. |
| `returnsSemantic` | string | yes | - | The role to match: `command`, `query`, `predicate`, `factory`, `mapper`, `validator`, `initializer`, `handler` or `builder`. Exact match, case-insensitive. |
| `scope` | string | no | `solution` | `solution`, a namespace prefix or a type's full name. |
| `includeTests` | boolean | no | `false` | Include test-project methods. |

**Response.** `scope`, `note`, `returnsSemantic`, `methodsScanned`, `matches`, `availableReturnsSemantics` and `testMatchesFiltered`. Each hit carries the method's `name`, `declaringType`, `namespace` and its role.

**Notes.**

- The role is computed from the method name and return type by an ordered rule set - the first matching convention wins. A method that matches no convention carries no role and is not listed.
- This is a deterministic Roslyn fact, distinct from `find_by_semantics`, which queries the resolved role that may be asserted or heuristically guessed.
- The test filter is the reason this tool exists in its current form: `Validate*` and `Assert*` test methods would otherwise own the role list. `testMatchesFiltered` shows how many were removed.
- On zero matches, `availableReturnsSemantics` lists the roles actually present in scope, so read an empty result as "unknown role", not as "no such methods in production"; `testMatchesFiltered` tells the two apart. An empty `availableReturnsSemantics` means none was recorded in a scope that was scanned.
- The list is capped at 200.

### `find_by_code_traits`

Finds methods by a deterministic code trait - what a method's body does, computed by Roslyn and stored. Use it for hot-path and allocation reviews, AOT and trimming audits, and error-path reviews.

**Availability:** not part of the default tool set; use the `Full Select` profile or the `AICB_MCP_TOOLS` override.

| Parameter | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `sessionId` | string | yes | - | The session id or a solution path. |
| `trait` | string | yes | - | One of `linq`, `linq-in-loop`, `reflection`, `throws`. Case-insensitive; any other value is rejected. |
| `scope` | string | no | `solution` | `solution`, a namespace prefix or a type's full name. |
| `includeTests` | boolean | no | `false` | Include test-project methods. |

What each trait means:

| Trait | Meaning |
|---|---|
| `linq` | Uses LINQ operators - relevant for hot-path and allocation review. |
| `linq-in-loop` | A real `System.Linq` operator evaluated inside a loop body - a per-iteration allocation and complexity smell. This is a strict subset of `linq`. |
| `reflection` | An external call or read whose receiver type is reflection infrastructure: `System.Reflection.*`, `Type.*`, `Activator`, `AppDomain`, `object.GetType()` or expression trees. Matched on the receiver, never on a bare member name, so a WPF `DependencyObject.GetValue`/`SetValue` accessor or a `typeof(...)` in an attribute or dependency-property registration does not count. |
| `throws` | Contains a `throw` statement - relevant for error-path review. |

**Response.** `scope`, `note`, `trait`, `traitReading` (on `reflection` only), `methodsScanned`, `matches` and `testMatchesFiltered`. Each hit carries the method's `name`, `declaringType` and `namespace`. A `reflection` answer carries `traitReading`: this trait is anchored on the receiver of a call or read, while the `UsesReflection` flag in the exported `METHOD_INFO` is set by other signals (any `typeof`, bare reflection member names), so the two can disagree about the same method in either direction. Both readings are kept on purpose.

**Notes.**

- Two traits are deliberately not offered: `isAsync` is already visible in the signature, and I/O is covered by `find_by_side_effects` with the `io` token.
- This axis has no suggestion list, so `testMatchesFiltered` is the only thing that separates "no such methods in the scanned set" from "no such methods". Check it before concluding anything.
- `reflection`, `linq-in-loop` and method-syntax `linq` exist only where a call target resolved. In a project with unresolved references they are false for every method there, and so they are for a call on a type the project lacks (an unrestored package, an unresolved COM library). Such a run leads the answer with a note naming the unresolved projects, the projects without restore output and the projects with unresolved COM references - cross-check with `get_diagnostics.incompleteProjects`. A `throws` answer carries no such note, because no missing type affects it.
- Accessors and constructors with a body are scanned as units of their own (`get_X`, `set_X`, `.ctor`).
- The list is capped at 200.

### `find_by_semantics`

Finds symbols whose resolved semantics match the given criteria. All provided filters must match (logical AND). Use it to find, for example, all domain services, all view models, or everything whose responsibility mentions a keyword.

**Availability:** part of the default tool set.

| Parameter | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `sessionId` | string | yes | - | The session id or a solution path. |
| `layer` | string | no | - | Match the resolved layer exactly (whole value, case-insensitive): `Domain`, `Application`, `Infrastructure`, `Presentation` or `Contracts`. |
| `role` | string | no | - | Match the resolved role exactly. Inferred type roles: `Service`, `Helper`, `Model`, `Record`, `Interface`, `Enum`, `Builder`, `ViewModel`, `Converter`, `Controller`, `Middleware`, `Attribute`, `Exception`, `EntryPoint`, `ContractModel`, `Type`. There is no `Repository` role - repositories classify as `Service`. Methods carry a method-category role, for example `Query`, `Command`, `Mapping`, `Validation` or `Orchestration`. |
| `domain` | string | no | - | Free text, matched as a case-insensitive substring of the resolved domain (derived from naming and namespace). |
| `responsibility` | string | no | - | Free text, matched as a substring. Types only - methods have no such axis. |
| `minConfidence` | string | no | `any` | `any` (includes guessed values) or `asserted` (only `fact` and `ai`). Any other value is rejected. |

At least one filter is required.

**Response.** `criteria`, `note`, `minConfidence`, `matches`, `verifiedAbsentAxes`, `availableAxisValues` and `nearMisses`. `verifiedAbsentAxes` lists the axes the developer declared as none, so an axis that matches nothing there is a declared fact, not missing data.

- `criteria` echoes the applied filters and their mode: `role=View` for an exact closed-vocabulary match, `domain~order` for a substring match.
- Each hit carries the symbol's `kind`, `name`, `declaringType`, `namespace` and, per matched axis, the matched value together with its provenance: `fact`, `ai` or `inferred`.
- `nearMisses` appears whenever a closed axis (`role`, `layer`) was queried and some present value contains the query without being it. Each entry names the value and how many symbols carry it. These values are counted apart and named in a leading note, never listed as matches.

**Notes.**

- The difference between exact and substring matching is the point of this tool: `role="View"` is one view, not every view model.
- On zero matches, `availableAxisValues` lists the values actually present in this solution for each queried axis - read an empty result as "unknown value", not as "no such symbols".
- Asserted values can differ from the inferred defaults and keep their own spelling, for example `viewmodel` next to the inferred `ViewModel`. The case-insensitive match folds `viewmodel` into `ViewModel`; hyphenated refinements stay apart and show up as near misses.
- The list is capped at 200.

### `confidence_map`

Reports the provenance of each semantic field of a symbol or a scope: is the value a deterministic Roslyn truth, a developer assertion, a heuristic guess, or explicitly declared absent? Use it to know what is known and what is guessed before you trust a symbol's role, layer or domain.

**Availability:** not part of the default tool set; use the `Full Select` profile or the `AICB_MCP_TOOLS` override.

| Parameter | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `sessionId` | string | yes | - | The session id or a solution path. |
| `symbol` | string | no | - | An exact, case-sensitive type or method name for one symbol. Omit to map a whole scope. |
| `scope` | string | no | `solution` | When `symbol` is omitted: `solution` maps every symbol, or a namespace or type-name prefix narrows it. Ignored when `symbol` is given. |
| `summaryOnly` | boolean | no | `false` | Return only the solution-wide tally, without the per-symbol entries. Use it on a large solution where the full per-symbol map would exceed the token limit. |

**Response.** `note`, `scope`, `entries` and `tally`. The scope echoes `symbol` when you queried one symbol.

- Each entry carries the symbol's `kind`, `name`, `declaringType`, `namespace`, its `fields` (each field with its provenance token) and the per-token counts `factCount`, `aiCount`, `inferredCount` and `verifiedAbsentCount`.
- The four provenance tokens are: `fact` (deterministic Roslyn truth), `ai` (developer-asserted via an `<ai>` annotation), `inferred` (heuristic guess, low confidence) and `verified-absent` (the developer explicitly declared "none").
- `tally` aggregates over the scanned scope: the four token counts (summed over fields), `symbolsScanned` and `symbolsWithoutProvenance`.

**Notes.**

- The axes recorded per symbol include role, layer, context, domain and responsibility, among others; the map reports whatever is recorded.
- On a codebase with no `<ai>` annotations at all (fact, ai and verified-absent all zero - the normal state of a foreign codebase), a solution-scope answer leads with a note saying that every value is heuristically inferred, because the known-versus-guessed distinction does not exist there. A narrowed or per-symbol map is scope-filtered and cannot carry that codebase-wide claim.
- `summaryOnly=true` omits the per-symbol entries; the entries envelope still reports the true total and `truncated`.
- The entries are capped at 200.
- Works on a recalled session; provenance is stored.

## 8.2 Dead code, cycles and metrics

### `find_dead_code`

Lists dead-code suspects as a queryable list, where the quality insights only give a top-20 aggregate.

**Availability:** part of the default tool set.

| Parameter | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `sessionId` | string | yes | - | The session id or a solution path. |
| `scope` | string | no | `solution` | `solution`, a namespace prefix or a type's full name. |
| `includeTests` | boolean | no | `false` | Include test-project methods and types. |
| `kinds` | string | no | `method` | `method` - private methods with no detected caller; `type` - types with no incoming reference in the reliable reverse type fan-in; `all` - both. |

**Response.** `scope`, `note`, `methodsScanned`, `deadMethods`, `typesScanned`, `deadTypes`, `methodsIneligible`, `typesIneligible`, `typesUnexamined`, `testMethodsFiltered`, `testTypesFiltered`, `methodsIneligibleNotPrivate`, `methodsIneligibleFrameworkInvoked`, `methodsIneligibleUnanalyzedCallers`, `typesIneligibleStructural`, `typesIneligibleTestScaffolding`, `typesIneligibleFrameworkActivated`, `typesIneligibleMarkupReferenced`, `methodsJudged` and `typesJudged` (what was judged: scanned minus ineligible, counted per type and project, not per row) and, where they apply, `generatedCodeNote`, `namesakeHiddenNote`, `inertGeneratedUsersNote`, `publicApiNote`, `packageContentNote` with `deadTypesFromPackageContent`, `frameworkInvokingAttributes` and `typeWithholdingAttributes` (each with an `...Omitted` tail), `solutionAttributesNote`, `typeAttributesNote` and `conventionNamesNote`. The counters are omitted at zero. Each dead method carries `name`, `declaringType` and `namespace`; each dead type carries `name`, `kind`, `accessibility` and `namespace`, and `publicApi: true` on a library's public type; a candidate in a project where a source generator did not run also carries `missingGeneratedCode: true`. Rows that would otherwise read alike say which one they are: member rows add `declaringTypeFullName` and `signature` (overloads, members of nested or generic namesakes), type rows `fullName`, and a row names its `project` whenever another project compiles the same declaration. A file that several projects compile is one row naming those projects in `projects`, and a multi-targeted project is named by the builds that declare the row, or by its plain name where all builds do. The scanned, ineligible, attribute and test-filtered counts count one per declaring file as the rows do, so a file several projects compile counts once. Each axis is capped at 200.

| Field | Meaning |
|---|---|
| `kept`, `keptNote` | Candidates that a code note keeps on purpose (see "Code notes" below), listed apart instead of hidden: per entry the `reason`, `via` (for a note in another tool's spelling, the attribute or rule it was read from, such as `UsedImplicitly` or `IDE0051`), the note's `file` and `line`, the declaration's `lines` and any `caution` text. |
| `notesNoLongerNeeded` | Noted code that has users again, with `users`: the note can go. |
| `notesWithoutReason` | A `keep` note without a reason: incomplete. |
| `keepHint` | Once, when anything is listed: how to write a note (`Kept on purpose? Write /// <ai keep="who or what uses it" /> on the line above the declaration.`). |
| `internalMethodsWithoutCallers`, `internalWithoutCallersNote` | Internal methods without any recorded caller, as a capped list apart from the verdict: a disclosure, not a verdict, because an assembly that `InternalsVisibleTo` names is not seen. |
| `docCrefOnlyUsers`, `docCrefOnlyNote` | On a listed method that another type's documentation comment names: those types. The method stays listed, because removing it breaks the reference. |
| `docCrefOnlyTypesNote` | Types left off the list only because documentation `cref`s name them. |
| `dynamicCallNote` | Methods whose name a call on a `dynamic` receiver uses stay listed and are marked `namedByDynamicCall: true` (including calls in property accessors, operators, constructors' base arguments and every target framework's build). So is a method that a reflection lookup by constant name (`GetMethod`, `GetRuntimeMethod`, `GetMember`, `GetDeclaredMethod`, `InvokeMember`, `Expression.Call`) can reach on a type the code does not name, such as a parameter's `GetType()`: a lookup that sees public members only marks only a public method, an ignore-case lookup matches any case. The `list_insights` finding `quality-dead-code-private` carries the same caveat. |
| `unloadedFriendsNote` | Internal rows in a project that grants its internals to an assembly the solution does not load carry `unloadedFriends` (up to three names) and `unloadedFriendsCount`. |
| `uncompiledSourceFilesNote`, `uncompiledSourceFiles` | Source files in a project folder that no loaded build compiles (for example the platform files of a target framework this load did not include), per project with `project`, `files` and `examples`. |
| `scaffolding` | On a listed static class that documentation snippets hold: `mdsnippets` (the repository uses MarkdownSnippets and the class holds a named region) or `samples-path` (the class sits under a samples, docs, examples, snippets or demos folder). The row stays listed. |
| `namesakeHiddenNote` | Names types kept off the list only by the users of a same-named type. |
| `inertGeneratedUsersNote` | Names types kept off the list only by generated documents that nothing uses. |
| `frameworkInvokingAttributes` | The attributes that kept private methods off the list because a framework may use them to call the method, the largest first, at most 10, each with `attribute` and `methods`; `frameworkInvokingAttributesOmitted` counts the names beyond the cap. |
| `typeWithholdingAttributes` | The same for the type axis: the method attributes that withheld types, with `typeWithholdingAttributesOmitted` for the tail. |
| `declaredInSolution` | `true` on an entry of the two lists above when the solution declares that attribute itself. |
| `solutionAttributesNote` | Present when such an attribute is declared in the solution: aicb cannot tell whether a host reads it. |
| `typeAttributesNote` | Names listed dead types that carry a type attribute a host may discover a type by (a plugin or cmdlet attribute, for example), grouped by attribute, and names the host the solution uses where it can (such as PowerShell or xUnit). |
| `conventionNamesNote` | Names listed dead types ending in `Handler`, `Endpoint(s)` or `Consumer`, which a message or endpoint framework may find by name alone, and names the host the solution uses where it can (such as Wolverine). |
| `deadTypesFromPackageContent`, `packageContentNote` | Types a NuGet package compiles into every project as a content file: withheld with a count and a note instead of one row per project. |

The three notes say what to check before deleting; they change no verdict - the types stay listed.

**Notes.**

- The method axis is deliberately limited to private methods: public and internal methods have framework escapes - reflection, dependency injection, event handlers, source-generated callers - that the call graph cannot see. A private method a framework may call (`[RelayCommand]` and other framework attributes, partial methods, markup or designer event handlers, a static `Main`, a record's `PrintMembers`, `ShouldSerialize`/`Reset` methods) is skipped, and so is a method whose caller list was not analyzed (unresolved references, explicit interface implementations - also one whose interface did not bind, counted under `methodsIneligibleUnanalyzedCallers`) - skipped, not guessed. A method carrying any attribute that a framework may use to call it is skipped as well (an attribute that only describes code still lets it be judged); `frameworkInvokingAttributes` names which attributes withheld verdicts. A markup-only caller counts as a real caller, so for example a Blazor `@onclick` handler or a method only a WinUI `{x:Bind}` calls is not reported. A `nameof` of a method in an attribute of a method, property, field, event, indexer or type (a `CanExecute` name, for example) counts as a use, and so does a reflection lookup that fetches the method by `nameof` (`GetMethod(nameof(M))`).
- Methods of private nested types are judged by their effective accessibility, so a public method of a private nested type can be reported unused. The methods of a file-local type (`file class`) are judged as private ones, not listed under `internalMethodsWithoutCallers`. Members of private types in a project that did not load completely, or whose base list could not be bound, are left unjudged.
- Committed `*.Designer.cs` and `*.g.cs` files are read for references but never judged: nothing declared in them is reported as a candidate.
- A partial type is one candidate and one scanned type, judged as a whole: an exemption one of its declarations earns (a static `Main`, for example) holds for the whole type.
- A candidate marked `missingGeneratedCode: true` sits in a project where a source generator or the WPF markup compiler did not run; `generatedCodeNote` counts them. Treat them as unjudged, not as dead - the missing code may be their caller.
- The type axis subtracts the structurally fan-in-invisible forms: interfaces, `*Extensions` classes (static classes are judged), framework-, DI- and reflection-activated types (a MEF part - a type with an export attribute on itself or on a method, property or field - among them, counted under `typesIneligibleFrameworkActivated`, as is a type with a `[ModuleInitializer]` method or a method carrying an attribute a framework may use to call it), WPF/XAML types and MVC controllers. The polyfills the compiler needs where the project uses the feature (`IsExternalInit`, `RequiredMemberAttribute`, `CompilerFeatureRequiredAttribute`, `ExtensionAttribute`) are not listed either.
- A type used only through one of its nested types (for example `using static Outer` or `Outer.Inner` as a type argument), and an outer type holding a nested type a framework creates, is not listed; a nested type that names only its sibling does not keep the outer type off the list. A method looked up by reflection with a constant name on `typeof(T)`, through a local holding `typeof(T)` or through `MakeGenericType`, and a custom marshaler's factory method, count as used.
- A type is used when a `.cshtml` view the Razor generator compiled, a file of top-level statements, source-generated code, an ASP.NET Web Forms `Inherits=` or `Class=` directive, or markup naming it as a nested `prefix:Outer+Inner` type references it (see `find_usages`). A generic type parameter named like a solution type is not a use of it.
- What a source generator declares is never judged, like committed `*.Designer.cs` and `*.g.cs` files.
- Where a dead-type candidate is reachable from a Visual Basic or F# project, the note says `NOT ANALYSED` and names the projects: a use there leaves no edge.
- **Library public API.** A type of an assembly that builds a library (DLL or winmd) and is visible outside it - public, or protected or protected internal inside a derivable container, all the way out - stays listed and carries `publicApi: true`. A consumer outside this solution records no edge here, and the solution cannot say whether the library is published. `publicApiNote`, ahead of the lists and omitted when nothing is marked, counts the marked types (`LIBRARY PUBLIC API: <marked> of the <listed> listed types carry publicApi:true ...`) and says to settle whether the library ships before deleting one. Nothing is exempted, so an application built from libraries can list many marked rows.
- When `.cshtml` views were not compiled by the Razor generator, a non-empty candidate list carries the `VIEWS NOT READ` sentence (see `find_usages`).
- An answer that lists candidates leads with a note saying what the zero behind each candidate does not prove, and how to confirm one before deleting it. On a run with projects without restore output, an answer that lists dead types opens with the `PROJECTS WITHOUT RESTORE OUTPUT` note (see `find_usages`); `find_production_dead` does the same for a non-empty answer.
- An empty answer is qualified only when the absence was structurally guaranteed. `methodsIneligible` counts scanned units the predicate could never judge and is split into `methodsIneligibleNotPrivate` (the deliberate policy), `methodsIneligibleFrameworkInvoked` (private methods a framework may call, as listed above) and `methodsIneligibleUnanalyzedCallers` (private methods with no analyzed caller list - the blind spot this axis exists to find). `typesIneligible` is split into four exemption families: `typesIneligibleStructural`, `typesIneligibleTestScaffolding`, `typesIneligibleFrameworkActivated` and `typesIneligibleMarkupReferenced`.
- If none of the scanned units was eligible - an abstractions namespace consists only of interfaces, for example - the note says that the scope could not have produced a candidate, so a bare "0 dead" is never read as an all-clear.
- When the default method axis ran alone and found nothing, the note reports how many types in the scope the type axis would have judged and did not; the field `typesUnexamined` carries that count. A zero over an eligible population that still skipped some private methods as unanalyzed is qualified the same way.
- `testMethodsFiltered` and `testTypesFiltered` report candidates the default test filter removed, so a zero that is the filter's does not read like a zero that is the code's.
- Works on a recalled session.

**Code notes: code that is unused on purpose.** A note on the line above a declaration says that the code is kept on purpose and why:

```csharp
/// <ai keep="Loaded by name from plugins.json." />
private void Activate() { ... }
```

`/// <ai caution="..." />` warns before a change without changing any verdict. aicb also reads what the code already says in other tools' spelling: `[UsedImplicitly]`, `[PublicAPI]`, an attribute marked `[MeansImplicitUse]`, `[IsNotDeadCode]`, `[DynamicallyAccessedMembers]` on a type, a suppressed IDE0051, IDE0052, CA1812 or CA1823, and the target of a `[DynamicDependency]` (down to one overload where the signature names one). Notes on indexers, positional record parameters and C# 14 extension members are read too, and a note on a member alone counts even when the solution has no other note. `find_dead_code`, `find_production_dead` and the unused-code insights of `list_insights` decide without the notes, then list noted code separately under `kept`, with its reason and its lines, instead of hiding it. A note on code that has users again is reported under `notesNoLongerNeeded`, and a `keep` without a reason under `notesWithoutReason`. All of these fields are omitted when the solution has no note. Values of `<ai>` tags that contain XML entities (`&amp;`, `&lt;`) are shown decoded in every answer.

### `find_production_dead`

Finds production-dead symbols - public or internal types and methods that are used, but only by tests. This is the feature you built and tested but never wired into production. It is exactly what `find_dead_code` misses, because a symbol with test callers has a fan-in greater than zero.

**Availability:** not part of the default tool set; use the `Full Select` profile or the `AICB_MCP_TOOLS` override.

| Parameter | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `sessionId` | string | yes | - | The session id or a solution path. |
| `scope` | string | no | `solution` | `solution`, a namespace prefix or a type's full name. |
| `kinds` | string | no | `all` | `all` (methods + types), `method` or `type`. |

**Response.** `scope`, `note`, `publicApiNote` (where it applies), `methodsScanned`, `candidatesWithoutAnyCaller`, `deadMethods`, `typesScanned`, `deadTypes`, `methodsIneligible` and `typesIneligible`, plus `kept` and `keptNote` for code a code note keeps on purpose (see "Code notes" under `find_dead_code`). A dead type that only documentation comments name carries `docCrefOnlyReferrers`, the comments a removal would break; a documentation comment is not a production use. Each method carries `name`, `declaringType`, `namespace` and `testCallerCount`; each type carries `name`, `kind`, `accessibility`, `namespace` and `testReferenceCount`; either carries `publicApi: true` when it belongs to a library's public API. Rows that would otherwise read alike add `declaringTypeFullName` (method rows; one row stands for all overloads), `fullName` or `project` (type rows), and a row names its `project` whenever another project compiles the same declaration. A type of a file that several projects compile is one row with `file`, `projects` and `declinedIn`, and a multi-targeted project is named by the builds that declare it. Types are counted and exempted as in `find_dead_code`, and a copy of a linked file that another project's production code uses is not listed. Each axis is capped at 200.

**Notes.**

- The predicate is: direct callers exist, and the production impact is zero - the same production fan-in that `impact_of_change` reports. The test callers prove that the symbol is real and reachable rather than reflection-only noise; the production zero flags it as unwired.
- Methods are judged over their dispatch family: the method itself plus the same-named members of its declaring type's ancestry (base chain and interfaces, transitively). A call bound to `IFoo.Bar` records its edge on `IFoo.Bar`, so an interface member's production callers are seen and a concrete implementation is not a false positive, while a same-named method on an unrelated type neither lends evidence nor suppresses it. Where an interface has several implementers, the count can include tests that ran against a different one.
- Every judgement is made per declaration: the family starts from the candidate's own declaration and its own ancestry, and its production impact is the per-declaration closure `impact_of_change` reports, so a same-named type in another project or namespace neither lends callers to a candidate nor takes them away. A partial type split over several files is one row. A `partial class Program` in the global namespace - the declared half of a top-level-statements entry point - is an entry point, not a candidate. Nothing declared in a committed `*.Designer.cs` or `*.g.cs` file is reported.
- Dispatch and framework escapes are exempt: virtual, override and abstract members; well-known interface members such as `Dispose` or `Equals`; `On*` event handlers; `[RelayCommand]` and serialization-callback attributes; and whole XAML, test-scaffolding and framework-host types. Types use the same exemption taxonomy as `find_dead_code`, MEF parts included; static classes are judged. A plug-in of a solution abstraction that production code wires by name for all its other implementations is judged. A reference from a type's own nested type is not production use of it; a type that tests reach only through one of its nested types is listed with those tests, and production code that reaches only a nested type keeps the outer type.
- **Library public API.** As in `find_dead_code`, a type of a library's public API carries `publicApi: true`, and so does a public method of such a type, or a protected or protected internal one where the type is neither sealed nor static. Nothing is exempted; `publicApiNote` (`LIBRARY PUBLIC API: ... methods and types carry publicApi:true ...`) says that a consumer outside the solution records no edge, so for them 'no production caller' covers this solution only.
- Uses from `.cshtml` views the Razor generator compiled are read here as in `find_usages`; when views were not compiled, a non-empty candidate list carries the `VIEWS NOT READ` sentence (see `find_usages`).
- Test-project symbols are the callers that matter here, never candidates themselves: a test method is not production-dead. A field initializer in a test class counts as test code, not as a production consumer.
- `candidatesWithoutAnyCaller` counts public or internal methods dropped because they have no caller anywhere in their dispatch family. Nothing proves them real, so they are not production-dead - but `find_dead_code` will not show them either, because its method axis is private-only. This number is the only sign that this class exists.
- The tool errs toward under-reporting: a symbol reached only via reflection, dependency injection or a source generator that static analysis cannot see is exempt. What a flag establishes with high confidence is the test usage; the production zero beside it is recorded, not proven, and the answer's own note says so. An empty result is not proof either.
- An empty answer is qualified only when it was structurally guaranteed: a scope that matched nothing says so instead of posing as clean, and a scope where no scanned unit was eligible reports "not judged here" with the ineligible counts.
- Works on a recalled session.

### `find_god_objects`

Finds "god object" candidate classes - a class with too many members, a Single Responsibility Principle smell and a prime refactoring target. It is the queryable, scoped, member-count-ranked twin of the `quality-large-classes` quality finding, and it returns the per-class member breakdown so the split is actionable.

**Availability:** not part of the default tool set; use the `Full Select` profile or the `AICB_MCP_TOOLS` override.

| Parameter | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `sessionId` | string | yes | - | The session id or a solution path. |
| `minMembers` | integer | no | - | The member-count floor: only classes with at least this many members are listed. Values below 1 are raised to 1. Raise it, for example to 40, for only the worst offenders; lower it to explore. Omitted, the floor is the boundary of the `quality-large-classes` finding: one above the active quality profile's threshold (26 members in the built-in profile), so the tool lists the classes that finding reports. |
| `scope` | string | no | `solution` | `solution`, a namespace prefix or a type's full name. |
| `includeTests` | boolean | no | `false` | Include test-project types. |

**Response.** `scope`, `minMembers`, `classesScanned`, `matches` and `testMatchesFiltered`, and `minMembersFrom` when the floor came from the quality profile: it names the profile, and says so when that profile switches the finding off. Each match carries `name`, `namespace`, the total `members` and the breakdown `methods`, `properties` and `fields`. Ranked by member count descending, capped at 200.

**Notes.**

- Only classes are considered; records, structs and interfaces are excluded, as in the quality finding.
- The member count is the class's declared methods plus properties plus fields. A partial class is one row, its members summed over all its declarations, as in the `quality-large-classes` finding; `classesScanned` counts it once. Constructors, operators and source-generated properties are deliberately not counted.
- The floor is inclusive: a class with exactly `minMembers` members is listed.
- Without `minMembers` the tool reads the active quality profile from the server's default configuration database, which is upgraded on open if it is older; pass `minMembers` to stay without a database.
- On a ranked answer, a non-zero `testMatchesFiltered` is a warning about the top of the list, not only about its length: the filter can remove the largest class of all while the remaining list still looks complete.
- Works on a recalled session.

### `symbol_metrics`

Queries per-method complexity directly, or ranks the complexity hotspots. Both metrics are always returned: McCabe cyclomatic complexity (the number of independent paths) and SonarSource-style cognitive complexity (how hard the method is to understand: a nesting penalty, `else` and `catch` counted, boolean-operator runs collapsed).

**Availability:** part of the default tool set.

| Parameter | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `sessionId` | string | yes | - | The session id or a solution path. |
| `symbol` | string | no | - | An exact, case-sensitive method name, bare (every same-named method) or qualified as `Type.Member` (that type's member only). Omit to rank all methods by complexity. |
| `minComplexity` | integer | no | `0` | When ranking: include only methods whose ranking complexity is at least this value. `0` means no filter. |
| `scope` | string | no | `solution` | When ranking: `solution`, a namespace prefix or a type's full name. Ignored when `symbol` is given. |
| `includeTests` | boolean | no | `false` | When ranking: include test-project methods. Ignored in the by-name lookup. |
| `rankByCognitive` | boolean | no | `false` | When ranking: sort and filter by cognitive complexity instead of cyclomatic complexity. Both numbers are always present per method; this only changes the axis. Ignored in the by-name lookup. |

**Response.** `scope`, `mode` (`symbol` or `ranked`), `note`, `minComplexity`, `minComplexityBoundary`, `methodsScanned`, `methods`, `nearest` and `testMethodsFiltered`. Each method entry carries `name`, `declaringType`, `namespace`, `cyclomaticComplexity`, `cognitiveComplexity` and `parameterCount`, plus `project` where two projects compile the same type. There is one row per declaration: a row carries `projects` when several projects compile its file alike, and `methodsScanned` and the test-filtered count count declarations. Capped at 200 - the top entries when ranking.

**Notes.**

- The complexity floor is inclusive: a method whose ranking complexity is exactly `minComplexity` is listed, and a filtered answer states that in `minComplexityBoundary`. `solution_metrics` counts methods over its threshold strictly, so at the same number its count is smaller by exactly these boundary methods.
- The by-name lookup is never filtered by tests or by the floor, and it also resolves a user-defined operator, an accessor or a constructor by its metadata name (`op_Equality`, `get_Items`, `.ctor` - the last unions every constructor in the solution). The ranked hotspot view stays methods-only.
- A by-name lookup that matches no method carries a `nearest` suggestion, the closest declared name; a `global::`-qualified name that matches nothing gets a note naming the types that do declare that member. If the exact name resolves to a declared type rather than a method, the note says so and points to `find_symbol` or `symbol_signature`. An empty ranking never steers: nothing above the complexity floor is a measurement, not a typo. The other way to an empty ranking is a `scope` that matches no namespace: `methodsScanned` is then `0`, and a `note` says where to look instead (the namespace of a type the prefix names, the namespaces that contain the prefix, or the closest namespace).
- `testMethodsFiltered` counts the test-project methods the filter removed; it is counted over the removed population, which `methodsScanned` does not include, so it can exceed that number. When the strongest filtered method would have landed inside the shown ranks, a note names it and the rank it would hold - a count alone cannot tell you whether the missing entries sat at the bottom or at the top.
- When the two complexity axes would deliver different sets of methods, a leading note names the axis that ordered this list and the methods the other axis would have shown. The note stays silent when they agree.
- Works on a recalled session. A session recorded before cognitive complexity existed reports `0` for it.

### `solution_metrics`

Returns the solution-wide quality rollup in one call - the same numbers that the `--fail-on` quality gate evaluates.

**Availability:** part of the default tool set.

| Parameter | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `sessionId` | string | yes | - | The session id or a solution path. |
| `failOn` | string | no | - | A gate expression in `--fail-on` syntax, for example `critical>0 OR debt>120min OR ce-max>50`. An invalid expression or an unknown metric is rejected with the list of valid tokens. |
| `dbPath` | string | no | - | Path to an AIContextBuilder database. When set, the complexity threshold and the producer switches come from that database's active quality profile. Omit to use the server's default configuration database. |

**Response.** `metrics`, `scope`, `testMethodCount`, `testTypeCount`, `severities`, `debtMinutes`, `debtRating`, `complexityThreshold`, `complexityThresholdBoundary`, `qualityProfile`, `layerProfile`, `knownGateMetrics`, `gate` and `degradedProducers`, and a leading `note` when the run's core references did not resolve: `ceMax` and `caMax` can then be too low, while the type, method and complexity counts stay complete.

- `metrics` carries `typeCount` and `methodCount` (logical types - partial fragments merged, multi-targeted projects deduplicated; a member only an older target framework declares counts once), `complexityMax` and `complexityAvg`, `methodsOverComplexityThreshold`, `ceMax` and `caMax` (efferent and afferent coupling maxima). A generic type parameter that shares its name with a solution type is not counted toward that type's afferent coupling - here, in `architecture_overview`'s most-coupled types, or in the fan-in tools. Neither is a referencer whose name the compiler bound to an external library type, or that matches only in letter case; where several types share a name, a referencing type counts as a certain user wherever its code demonstrably uses one of them.
- `severities` counts the quality findings by `critical`, `warning`, `info` and `ok`; `debtMinutes` and `debtRating` are the technical-debt estimate, the rating a coarse letter from `A` (very low) to `E` (high).
- `complexityThresholdBoundary` states the boundary with the concrete numbers: `methodsOverComplexityThreshold` counts methods strictly above the threshold, while `symbol_metrics(minComplexity=...)` and the complex-untested finding use an inclusive floor.
- `knownGateMetrics` lists the valid metric tokens: `critical`, `warning`, `info`, `ok`, `debt`, `complexity-max`, `ce-max`, `ca-max`, `methods` and `types`.
- `gate` echoes the expression, `passed` and the `violatedClauses` when you passed `failOn`. It is advisory; the blocking gate remains the CLI.
- `degradedProducers` appears only when a producer failed during the run, in which case the severity counts and the debt figure are incomplete.
- `qualityProfile` and `layerProfile` disclose which profiles produced the numbers. On a server without a config DB and with no `dbPath`, a `configDbNote` adds that the built-in default quality profile judged - so a `qualityProfile` of `Default` is not mistaken for a database profile of that name.

**Notes.**

- The scope is production code only, matching the CLI gate: test projects are excluded from every number. The response says so itself with `scope: "production"`, and `testMethodCount` and `testTypeCount` carry the excluded test-side tallies in the same units - `methodCount` plus `testMethodCount` is the full solution's method-unit count.
- The rollup is deliberately not triage-filtered: insight suppressions apply to the reading surfaces (`list_insights` and `get_insight`), while this rollup and the CLI gate keep counting every finding. On a triaged solution these severity counts are therefore higher than what `list_insights` returns, and that gap is the suppression set.
- Works on a recalled session. The line-based debt and long-method producers degrade the same way as the CLI gate on a recalled snapshot; the metric rollup itself is stable.
- The tool writes nothing of its own; an older database passed as `dbPath` is upgraded on open, as the server upgrades its own at startup.

### `detect_circular_dependencies`

Detects circular namespace dependencies - groups of namespaces that depend on each other in a cycle. This is a modularity smell that the C# compiler allows, unlike project-reference cycles, which it forbids. It complements layer-violation analysis with the orthogonal question of who is mutually entangled.

**Availability:** part of the default tool set.

| Parameter | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `sessionId` | string | yes | - | The session id or a solution path. |
| `scope` | string | no | `solution` | `solution` reports every cycle; a namespace prefix narrows the report to cycles that touch it. The analyzed graph stays the whole solution, so `namespacesScanned` does not change. |
| `includeTests` | boolean | no | `false` | Include test projects. Off by default, because a test-to-production reference is one-way and not an architecture cycle. |
| `pair` | string | no | - | A directed namespace pair, `'From.Namespace -> To.Namespace'` as an edge names it. The answer then lists every type reference that crosses that boundary under `pair`, not only the one witness. Matched exactly as the edge prints it, whatever `scope` is. A malformed pair, or a namespace paired with itself, is refused. |

**Response.** `scope`, `namespacesScanned`, `cyclesFound` and `cycles`. Each cycle lists the participating `namespaces`, its `size`, the `projects` in which they are declared, `edgeCount` and the witness `edges`. Each witness carries `fromNamespace`, `toNamespace`, `fromType`, `toType` and `typeEdgeCount`, and `docCrefOnly: true` where only a documentation comment makes the edge; the cycle carries `spansMultipleProjects` and, where such edges occur, `docCrefOnlyEdgeCount`. A documentation-only edge still counts toward the cycle. With the `pair` parameter the answer adds `pair`: `fromNamespace`, `toNamespace`, `inCycle`, `typeEdges` (each `fromType` and `toType`, the witness first), `typeEdgeCount`, `docCrefOnly` (only when every reference is in documentation alone) and `unscannedNamespaces` (a side no scanned type declares, so its zero says nothing). Without `pair` the answer is unchanged.

**Notes.**

- Each reported cycle is a strongly connected component of at least two namespaces, listing the participating namespaces plus witness type-to-type edges, one per directed namespace pair, that show why each link exists.
- Objects created inside method bodies and methods passed as delegates count as type uses, so a cycle can run through them; a record's compiler-generated `IEquatable<Self>` and an attribute on a local function or lambda are no dependencies.
- Each cycle's witness type pair is picked in a stable way, so a growing codebase moves a listed witness only where the new reference sorts in.
- Read the witnesses as examples, not as a work list: `edgeCount` counts directed namespace pairs, and each witness carries `typeEdgeCount` - how many distinct type-to-type references cross that one boundary. Where `typeEdgeCount` is 1, the example is the inventory; where it is higher, breaking the shown reference leaves the namespace edge standing and the next reference surfaces - ask again with `pair` for the full list of that boundary.
- A cycle inside one assembly is pure namespace organization and can be refactored freely. A cycle that spans assemblies means a namespace is reused across assembly boundaries - a different and often more telling situation, since project-reference cycles are compiler-forbidden.
- Namespace edges are derived from fully qualified facts, so a same-named type in two namespaces is never conflated, and external references are ignored. Only cycles inside the solution are reported.
- A clean, well-layered codebase returns zero cycles. That empty result is itself a useful signal.
- Cycles are capped at 100; assembly-spanning cycles come first, then the largest tangles. Each cycle's namespace list stays complete; only the witness edges are capped. Past 50 witness pairs a cycle lists 50, spread over its namespaces - one per from-namespace per round, the last, cut round picked by a fixed hash of the names, so the same in every run - marks `edgesTruncated` and says in `namespacesWithWitness` how many namespaces the listed witnesses start in.
- Works on a recalled session.

## 8.3 Patterns and documentation drift

### `find_structural_twins`

Finds symbols with the same structure as a type or method - the siblings a text search cannot see. Use it before editing one member of a family to find the others you must keep consistent.

**Availability:** not part of the default tool set; use the `Full Select` profile or the `AICB_MCP_TOOLS` override.

| Parameter | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `sessionId` | string | yes | - | The session id or a solution path. |
| `symbol` | string | yes | - | The exact, case-sensitive type or method name to find twins of. |
| `minSimilarity` | number | no | `0.8` | Minimum structural similarity, from 0 to 1. Higher is stricter; about 0.9 is near-identical, 0.6 widens the net, and 0.7 floods on a large codebase. Values outside 0 to 1 are clamped, and the answer says so. |

**Response.** `symbol`, `resolvedKind`, `minSimilarity`, `twins` and `note`. Each twin carries its `name`, a 0 to 1 `similarity` score, the `sharedDimensions` and `divergingDimensions`, its `namespace` and - on the method axis - the `declaringType` it is declared on. Capped at 100.

**Notes.**

- The comparison uses the declared shape, not what the bodies do: two methods with the same signature score high even when their implementations are unrelated.
- Both axes need a structural anchor. A type needs a base class or a non-ubiquitous interface; a method needs at least one modifier or a parameter of a non-ubiquitous type - `string`, the primitives, `object`, collection heads and `CancellationToken` are too common to mark a family. Without an anchor the signature collapses onto ubiquitous dimensions, where every base-less record or every parameterless `private void X()` would score 1.0. Such a seed returns no twins plus a note; that note means "structurally generic", not "no twins exist".
- Candidates above the threshold that share only the ubiquitous skeleton and carry no matching distinctive signal are suppressed as noise. The note reports how many out of how many - `totalFound` is the count after suppression, so do not subtract the two. Lowering `minSimilarity` will not turn suppressed candidates into twins.
- The seed is resolved by bare name, and there is no qualified `Type.Member` form. When the name has several declarations (partial fragments count once), the answer describes the first in enumeration order and the note says so, naming the other owners where they differ. Overloads on one type share an owner, so the note then states the count alone; use `symbol_signature` to see each declaration with its file.
- Test-project symbols are excluded from the candidates: structural twins are a production concern.
- If `minSimilarity` was outside 0 to 1, the note names the value you sent and the value that was used, and states that the whole answer describes the clamped threshold. A decimal comma is the usual cause on a non-English desktop.
- Works on a recalled session.

### `check_pattern_drift`

Given a set of symbols that should follow the same pattern - for example all your panel view models - computes the consensus shape and pinpoints which member deviates and in what dimension.

**Availability:** not part of the default tool set; use the `Full Select` profile or the `AICB_MCP_TOOLS` override.

| Parameter | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `sessionId` | string | yes | - | The session id or a solution path. |
| `symbols` | array of strings | yes | - | The type or method names that should share a pattern. Two are the minimum, three or more give a real consensus. Unknown names are reported, never silently dropped. A name several declarations share is measured as the first of them; a qualified name (`Type.Member`, `Ns.Type.Member`, `Ns.Type`) picks one type, but not one overload. |

**Response.** `consensusKind`, an optional `note`, `memberCount`, `conformingCount`, `consensusScalars`, `consensusSets`, `deviations` and `noConsensusScalars`.

- `consensusKind` is the majority kind (`type` or `method`), or `not_found` when none of the names resolved.
- `note` stands ahead of `memberCount`, the number it qualifies: it names repeated names (counted once) and names several declarations share (measured as the first only).
- `consensusScalars` and `consensusSets` are the published consensus shape: scalar dimensions with their shared value, set dimensions with their shared elements.
- `deviations` lists the members that differ from the consensus; each entry carries the `member`, its `resolvedKind` and the `deviations` as human-readable dimension lines. A member of the minority kind is flagged as a kind deviation, and an unresolved name is reported with `not_found`.
- `noConsensusScalars` lists scalar dimensions that were deliberately left out because no single value reached a majority, each with its observed distribution.

**Notes.**

- Consensus means majority: a dimension is published only when one value (scalar) or one element (set) is held by more than half of the members. A scalar on which the members merely disagree - three types in three different size buckets, say - is not published on a plurality or a tie. It is listed in `noConsensusScalars` instead, because reporting members against a shape none of them holds would manufacture the deviations this tool is asked to find.
- Read `noConsensusScalars` before `conformingCount`: "all conform" plus a dropped dimension means "they agree on the rest and share nothing there", not "they follow one pattern".
- A dimension that no member carries at all is passed over in silence rather than reported as a no-majority finding.
- Works on a recalled session.

### `check_doc_drift`

Finds documentation drift - XML documentation comments that no longer match a method's actual signature.

**Availability:** not part of the default tool set; use the `Full Select` profile or the `AICB_MCP_TOOLS` override.

| Parameter | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `sessionId` | string | yes | - | The session id or a solution path. |
| `scope` | string | no | `solution` | `solution`, a namespace prefix or a type's full name. |

**Response.** `scope`, `methodsScanned`, `methodsWithDocTags` and `findings`. Each finding carries the method's `name`, `declaringType`, `namespace`, its check `kind` and a human-readable `detail`. Capped at 200.

**Notes.**

- Two reliable, low-false-positive checks are performed. `param-not-found`: a `<param name="x">` whose name is not an actual parameter - a renamed or removed parameter, or a typo in the documentation. `return-on-void`: a `<returns>` on a method that returns `void`.
- A `<returns>` on `Task`, `Task<T>`, `ValueTask` or any other value-returning method is correctly not flagged: documenting the returned task is a standard convention, not drift.
- `methodsWithDocTags` counts the methods that carry a `<param>` or `<returns>` tag at all - the drift-checkable ones, not the summary-documented ones. Methods without such tags are skipped; there is nothing to check.
- Live only: this tool reads documentation facts that are not stored with a session, so it needs a live analysis. A recalled session is rejected with a pointer to refresh it.

---

[&larr; 7 Tool reference: impact, hierarchy, tests and DI](07-tool-reference-impact-hierarchy-tests-and-di.md) &middot; [Contents](README.md) &middot; [9 Tool reference: markup, export, review and insights &rarr;](09-tool-reference-markup-export-review-and-insights.md)
