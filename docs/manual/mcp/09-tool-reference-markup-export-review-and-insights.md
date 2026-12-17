[AICB - MCP Server](README.md) &middot; chapter 9 of 12

# 9 Tool reference: markup, export, review and insights

This chapter documents the tools for XAML/AXAML markup, for packing and exporting context, for reviewing changes, and for reading quality insights. All of them are called through an MCP client. Three of them can write: `export_markdown` writes a file when you pass `outputPath`, `export_model` writes its `outputPath`, and `diff_review` writes to the triage log when you pass `recordRegressions: true`. Everything else only reads.

Several tools accept a `dbPath` for the configuration database. When you omit it, the server's default configuration database applies - the same database the desktop application uses - so the quality profile and layer profile you configured there take effect. For `diff_review` with `recordRegressions: true`, that default also determines where the write goes.

Most tools take a `sessionId`. A session is created by `analyze_solution`, or on first use when you pass the absolute path of a `.sln`, `.slnx` or `.slnf` file; see "Sessions and staleness".

The default MCP profile exposes a curated tool set. Where a tool below is not part of it, its availability line says so and names the two ways to expose it: start the server with the `Full Select` profile (`aicb mcp --mcp-profile mcp-profile/full`), or set the `AICB_MCP_TOOLS` environment variable. Where a tool can be used as a sub-query of `batch`, the availability line says that too.

## 9.1 Markup: XAML/AXAML bindings and resource keys

Markup connects views to view-models and to resources by string. Resource keys have no C# symbol edge, while a resolved view-model's root `{Binding}` member is represented in the symbol graph as a low-confidence `(xaml)` edge; the graph does not retain the markup site's binding form. `find_resource_usages` and `find_binding_usages` scan current files on disk and therefore do not need `refresh_session`. `find_unresolved_bindings` instead reads the live analysis result: refresh after markup or view-model edits, and expect no findings from a recalled snapshot. Through a solution filter (`.slnf`) stored in another folder than its solution, the markup tools scan the projects of the solution the filter names, and an answer says when project directories were missing from the scan. Markup files in Visual Basic or F# projects are not scanned; a zero result counts them and says so.

### `find_unresolved_bindings`

**Purpose.** List silently broken bindings: a `{Binding X}` whose root member does not exist on its confidently resolved DataContext view-model - a typo, a removed or renamed member, or the wrong DataContext. The compiler does not catch this class of defect.

**When to use it.** After renaming or removing a view-model member, after moving a view to another view-model, and as a lint pass before a release.

| Parameter | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `sessionId` | string | yes | - | The session id returned by `analyze_solution` (or the absolute path to a solution file). |

**Coverage.**

- WPF/WinUI `.xaml`: the view-model is resolved through `d:DesignInstance` or through a unique `FooView` -> `FooViewModel` naming convention.
- Avalonia `.axaml`, and Avalonia views written as `.xaml`: `{Binding}` and `{CompiledBinding}`; the view-model is resolved only through `x:DataType` at scope level, so no naming convention applies, and a binding's own `DataType` types that binding. A method bound as a command counts as resolved.
- WinUI: the default XAML namespace resolves, a `DataTemplate` is typed by its `x:DataType`, a `{Binding}` scope typed by an interface also searches the interfaces it extends, and an `x:Bind` path that starts at an `x:Name` hiding an inherited member resolves. A WinUI project that also gets WPF through a referenced library reads its views as WinUI.
- MAUI and Xamarin.Forms: `x:Class`, `x:Name` and `x:DataType` on any element, template or binding are read, a binding that sets `BindingContext` redirects the context of the bindings below it, and `x:DataType="{x:Null}"` below the page root leaves its subtree untyped.
- A nested type written `prefix:Outer+Inner` in a `DataType`/`x:DataType`, written as `{x:Type ...}` or in the bare form, scopes its bindings to the nested type, not to its outer type.
- WinUI `{x:Bind}` is judged apart from `{Binding}`: each path segment is looked up on the page's `x:Class` or the template's `x:DataType`, and a segment absent on a type that is not partial is listed with `form: "xBind"` (`viewModel` is then the type it was looked up on).

**What is deliberately skipped.** A binding whose DataContext scope cannot be typed with certainty is never flagged: `ControlTemplate`/`Style`, a runtime DataContext, keyed resources, and a template without a `DataType`. WPF alone recovers an item template's type from the host's pinned `ItemsSource`; on Avalonia, a template without `x:DataType` - `TreeDataTemplate` included - is always skipped. Only view-models resolved with certainty and with a verifiable member surface are checked; source-generated members (`[ObservableProperty]`, `[RelayCommand]`) and inherited members count as resolved. The trade-off is a recall miss, never a false report.

**Response.**

| Field | Meaning |
|---|---|
| `count` | Number of unresolved bindings found. |
| `unresolvedBindings` | One entry per finding: `view`, `viewModel`, `member` (the absent root member), `line` (1-based line of the binding attribute; `0` means unknown). |
| `markupFilesScanned` | Markup files discovered by a live disk walk of the session's project directories. |
| `bindingSitesInMarkup` | Binding sites found by the same live walk - the markup population. |
| `sitesJudged`, `sitesSkipped` | The denominator of `count`: the binding sites whose root member was checked on a resolved type, and the sites the tool skipped. `null` on a session without a live verdict (a recalled snapshot); `0` there only when the live walk found no binding site at all. |
| `sitesSkippedBy` | The skipped sites, counted per reason. Omitted when nothing was skipped. |
| `sitesSkippedByView` | The skipped sites of each view, by reason, with their lines (capped at 100 views; `sitesSkippedByViewTruncated` names the views the cap left out). A site listed here was never judged, so a renamed site listed there is not one the tool checked. |
| `judgementNote` | Present only when the judged population differs from `bindingSitesInMarkup`, naming each part of the difference with its number: element-syntax `<Binding Path="X"/>` sites (counted as judged or skipped, but not in `bindingSitesInMarkup`, which lists the `{Binding}` form only), markup edited since the analysis (call `refresh_session`), and sites that could not be attributed, with how many of them are element-syntax sites. On a recalled session it says why both counts are `null`. |
| `note` | Present when the zero needs qualification: a session without a live binding verdict (a recalled snapshot), an incomplete analysis run, or a solution with no markup at all. |
| `xBindSitesInMarkup`, `xBindSitesJudged`, `xBindSitesSkipped`, `xBindSitesSkippedBy`, `xBindJudgementNote` | The `{x:Bind}` counterparts of the binding-site counts above. Present only where `{x:Bind}` sites exist; every `{Binding}` field is unchanged by them. |
| `razorFilesScanned`, `razorNote` | Present only where the solution has `.razor` files: how many there are, and the note that they are not judged here - the Razor compiler checks them, and `get_diagnostics` reports an unknown member at its `.razor` line. |

Note: `bindingSitesInMarkup` is the live scan total, not the denominator of `count` - it includes the scopes this tool conservatively skips. `sitesJudged` and `sitesSkipped` are the decisions of the same analysis pass that produces the findings, so a zero has a denominator. Read a hit as high-confidence evidence that you verify at its `file:line`, not as proof.

Note: identical findings from multi-targeted analysis instances are deduplicated, so a site is reported once, not once per target framework.

Note: the verdict is computed live during analysis and is not persisted. A session recalled from a saved snapshot therefore reports none, with `sitesJudged` and `sitesSkipped` at `null`, and the `note` says so. Call `refresh_session` after markup or view-model edits and run the tool again.

Note: the same findings also appear in `list_insights` as the `design-unresolved-xaml-binding` insight, so a review of that insight sees them without calling this tool.

Availability: in the default tool set; usable as a sub-query of `batch`.

### `find_resource_usages`

**Purpose.** Resource-key fan-in across the solution's XAML/AXAML markup and its C# sources - the question the C# symbol graph cannot answer, because resources are wired by string key.

**When to use it.** Before deleting or renaming a resource key. Deleting a still-referenced key compiles cleanly and throws only at runtime, so a text search is the wrong instrument: this tool also finds the references that live in C# string literals.

| Parameter | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `sessionId` | string | yes | - | The session id returned by `analyze_solution`. |
| `key` | string | no | `null` | The exact, case-sensitive resource key, e.g. `TextPrimaryBrush`. Omit it for the audit view. |
| `scope` | string | no | `"solution"` | `solution`, or a view-path substring (e.g. `AIContextBuilder.UI/`) to narrow which files are reported. |

**With a key.**

| Field | Meaning |
|---|---|
| `definitions` | Where the key is defined (`x:Key`), each with `view` and `line`. |
| `definitionCount` | Number of definitions in scope. |
| `references` | Every reference site with `view`, `line` and `kind`. |
| `referenceCount`, `staticReferenceCount`, `dynamicReferenceCount`, `codeReferenceCount` | Reference totals, split by channel. |
| `themeReferenceCount`, `callerMemberNameReferenceCount` | The totals of the two further channels below; present only when not zero. |
| `sameFileCollisions` | Duplicate definitions of the same key in one file (`key`, `view`, `lines`). |
| `referencesTruncated` | `true` when the reference list was capped at 200. |
| `scannedFileCount`, `scannedCodeFileCount` | Markup files and C# files read. |
| `note` | Present when there is something to qualify (see below). |

The `kind` of a reference tells you which channel it came through:

- `static` - `{StaticResource Key}`, resolved once at load time.
- `dynamic` - `{DynamicResource Key}`, re-resolved on every lookup, so it survives a theme swap. A brush that is swapped with the theme must be referenced dynamically.
- `theme` - WinUI's `{ThemeResource Key}`.
- `code` - a C# string literal whose text equals the key, the `TryFindResource` channel, reported with its file and line.
- `callerMemberName` - a C# member whose name is the key and that reads it through a `[CallerMemberName]` accessor indexing a resource dictionary or calling `FindResource` with that parameter, reported at the call site.

A markup extension the solution itself derives - directly or through its own types - from `StaticResourceExtension` or `DynamicResourceExtension` (for example a `{ui:ThemeResource Key}`) counts as its base's kind, `static` or `dynamic`.

Only same-file duplicates are reported as collisions: in a compiled resource dictionary a later duplicate silently shadows an earlier one, while a same-named key in a *different* file is usually a legitimate theme pair. Inside one file, these are not collisions either: one key defined once per theme of a theme dictionary (`Light`, `Dark`, `HighContrast`, `Default`; a duplicate inside one theme still is one), a key another element's resources redefine, a conditional-XAML Present/NotPresent pair, and Uno platform prefixes no build loads together. The keys of a theme dictionary are no deletion candidates.

The `note` distinguishes four states: the key is not found anywhere in the markup (misspelled - keys are case-sensitive - or it lives in a theme or library assembly); the key is defined but has no references; the key is referenced but has no definition in scope (it may be defined in a theme or library assembly); or the scan read no markup at all.

**Without a key (audit view).**

| Field | Meaning |
|---|---|
| `totalDefinedKeys` | Number of distinct keys defined in scope. |
| `neverReferencedKeys` | Every key with zero references, grouped with its definition sites (`key`, `definedIn`): the deletion candidates. |
| `neverReferencedTotal`, `neverReferencedTruncated` | True total and cap flag (list capped at 200). |
| `sameFileCollisions` | All same-file duplicate definitions in scope. |
| `scannedFileCount`, `scannedCodeFileCount` | Markup files and C# files read. |
| `note` | The fan-in scope note (see below), or the no-markup note. |

**Scope.** In the audit view the scope narrows which definitions are audited; references still count solution-wide, so a key referenced outside the scope is not a false orphan. With a key, the scope narrows both the definitions and the references that are reported, and the counts follow.

Note: the tool reads the current `.xaml`/`.axaml`/`.cs` files on disk (`bin`, `obj` and `.vs` are excluded). It is never stale after an edit, needs no `refresh_session`, and works on recalled sessions.

Note: only string keys are in scope. A structural `x:Key="{x:Type ...}"` is not seen; the long form `{StaticResource ResourceKey=...}` and the element `<StaticResource ResourceKey="..." />` are read. XML-commented markup is ignored.

Note: fan-in comes from the solution's markup and its C#. In markup: `{StaticResource}`, `{DynamicResource}`, WinUI's `{ThemeResource}` and the derived extensions above. In C#: string literals equal to the key, and members read through a `[CallerMemberName]` accessor (matched by name, not by type). A matching literal is not by itself proof of a resource lookup: it may be a test assertion or a documentation `cref` naming a same-named converter type. Still invisible are a key assembled at runtime (interpolated or concatenated), a source file that is not `.cs`, a resource-extension subclass that ships in a referenced library, and a third-party library template that resolves the key from its own assembly. Zero references means "verify before deleting", not proof.

Availability: in the default tool set; usable as a sub-query of `batch`.

### `find_binding_usages`

**Purpose.** Binding-path fan-in across the solution's markup. The symbol graph records a `{Binding}` root member against a resolved view-model as a low-confidence edge tagged `(xaml)`; this tool adds the site list, the resolution form, the deeper-path split and the forms the fan-in layer skips.

**When to use it.** Before renaming or deleting a bound member, to see every markup site that consumes it - and to see which bindings hang on an ancestor lookup instead of on the DataContext.

| Parameter | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `sessionId` | string | yes | - | The session id returned by `analyze_solution`. |
| `path` | string | no | `null` | The exact, case-sensitive bound member path, e.g. `GestureLabel` or `Foo.Bar`. Omit it for the inventory view. |
| `scope` | string | no | `"solution"` | `solution`, or a view-path substring (e.g. `AIContextBuilder.UI/Views/Dialogs`) to narrow which markup files are reported. |
| `form` | string | no | `null` | Form filter: `dataContext`, `elementName`, `relativeSource`, `source` or `xBind`. Omit it for all forms. Applies to both views. |

**With a path.**

| Field | Meaning |
|---|---|
| `sites` | Every binding site: `view`, `line`, `path`, `form`. |
| `siteCount` | True number of sites (the list is capped at 200). |
| `byForm` | Site counts per form: `dataContext`, `elementName`, `relativeSource`, `source`, and `xBind` when it is not zero. |
| `deeperSegmentSites`, `deeperSegmentSiteCount` | Sites that name the path only as a deeper segment of another member's path (see below). |
| `pathlessBindingCount` | Bindings that name no member at all - solution-wide, not narrowed by `scope` or `form`. |
| `sitesTruncated` | `true` when the site list was capped at 200. |
| `note` | The matching result, the deeper-segment disclosure and the fan-in scope note. |

The `form` of a site tells you what it resolves against:

- `dataContext` - the view-model; the only form that is a view-model member edge.
- `elementName` - another named element in the same scope.
- `relativeSource` - an ancestor, the templated parent, or self.
- `source` - an explicit object (a static, a resource).
- `xBind` - a WinUI `{x:Bind}` site, resolved against the page or the template's `x:DataType`.

**Matching rule.** A path matches as the whole path or as its root segment. `Foo` finds `{Binding Foo}` and `{Binding Foo.Bar}` - both consume `Foo`. The `Bar` in `{Binding Foo.Bar}` does not match: it is a member of `Foo`'s type. Such sites are reported separately under `deeperSegmentSites` with their own count, because a rename of the same-named member on the nested type goes through exactly them. When there are deeper-segment sites, the `note` names up to two of them and points at the list.

**Element hop rule.** On an `elementName` or `relativeSource` redirect, a leading `DataContext.` is the hop to the element's view-model, not a member: `{Binding DataContext.Cmd, RelativeSource={RelativeSource AncestorType=UserControl}}` - the item-template idiom for a command on the page view-model - is a site of `Cmd`. On a plain binding or a `Source=` binding the segment stays the root, because there the source is not an element by construction. A hop in the middle of a path, such as `PlacementTarget.DataContext.Cmd` in a ContextMenu, is not followed either; such a site roots at `PlacementTarget`.

**Without a path (inventory view).**

| Field | Meaning |
|---|---|
| `members` | Every distinct bound root member with `member`, `siteCount` and `byForm`, most-bound first. `{Binding Foo}`, `{Binding Foo.Bar}` and the hop form are one entry. |
| `distinctMemberCount`, `totalSiteCount` | Distinct members and total sites in scope. |
| `pathlessBindingCount` | Bindings that name no member - solution-wide. |
| `membersTruncated` | `true` when the member list was capped at 200. |
| `note` | The fan-in scope note, or a note about an unknown form filter. |

`pathlessBindingCount` covers an empty `{Binding}`, a parameters-only `{Binding Mode=OneWay}` and an attached-property path, so the listed sites and the markup's binding count differ visibly rather than silently.

Note: an unrecognized `form` value matches nothing rather than everything - widening a typo to "all forms" would answer a question nobody asked. The `note` names the typo and the valid values, so the zero is not read as a finding.

Note: this is markup-only fan-in. It sees the `{Binding}` markup-extension form (`{CompiledBinding}` too in `.axaml`) and WinUI `{x:Bind}` in the solution's own `.xaml`/`.axaml` files. A binding built in code-behind (`SetBinding`, `BindingOperations`), the element syntax `<Binding Path="..."/>`, a `{TemplateBinding}` and any path assembled at runtime are invisible here - zero sites means "verify before renaming or deleting", not proof. This scan also does not resolve the path against a DataContext; `find_unresolved_bindings` is the tool that checks whether a bound member actually exists on its view-model.

The tool reads the current files on disk, so it is never stale after an edit, needs no `refresh_session`, and works on recalled sessions.

Availability: in the default tool set; usable as a sub-query of `batch`.

### `find_sap_form_items`

**Purpose.** Map the forms of a SAP Business One add-on (`.b1f` files written by B1 Studio) to the C# that drives them: which item a field stands for, its type, caption and tab, the handlers wired to it, and every `GetItem` / `GetSpecificItem` access judged against the form. A UID the form does not declare, or a cast to an interface the item's type does not have, otherwise fails only at runtime.

**When to use it.** Before renaming or retyping a form item, or to find the code behind a button or a tab.

| Parameter | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `sessionId` | string | yes | - | The session id returned by `analyze_solution` (or the absolute path to a solution file). |
| `form` | string | no | `null` | A `.b1f` path or file name (for example `TourForm.b1f`), a FormType or a form class name. Omit it for the inventory of every form. An exact match on any of these wins over a path substring; a value that matches several forms names them and asks for the path. |
| `item` | string | no | `null` | An item UID (for example `Item_7`), the field the code assigns it to, or a substring of its caption (`&` is ignored). Omit it for every item of the form. Without `form`, the matching items of every form are listed. |

**Response.** JSON, in one of three views:

- **Inventory** (no `form`, no `item`): `forms` - each with its file, `formType`, title, item count, classes and the accesses with their verdict counts - plus `unboundClasses` (form classes for which no `.b1f` was found, with the reason) and totals.
- **One form** (`form`): its items in form order, each with `uid`, `type`, `caption`, `tab`, `dataBind`, `fields` (the fields the code assigns it to), `casts`, `handlers` and `sites`, then the form's data sources and the accesses that name no item.
- **Item search** (`item`): only the matching items, within the named form or across every form.

Every access by a constant UID gets a verdict: `ok`, `unknownItem` (the form declares no such UID), `typeMismatch` (a cast to an interface the item's type does not have) or `unjudged` (a system-form extension, a UID that matches only when case is ignored, an unreadable form or a class without its form; the note says which). An access whose UID is not a constant is only counted, in `nonConstantAccesses`.

**Notes and limits.**

- A form is bound to its class through `SAPbouiCOM.Framework.FormAttribute` (`[Form]`). Grid and matrix columns are created at runtime and are not in the form.
- The tool reads the analysis, not the disk: after an edit call `refresh_session`. Editing a `.b1f` file makes the session stale, and the next refresh reads the form again without running the design-time build again. A session recalled from a snapshot written before forms were read has no form census; the note says so, and `refresh_session(force: true)` reads them.
- The forms count without the tool, too: a form is a markup user of its class in `find_usages`, the `design-sap-b1-form-item-mismatch` insight lists the accesses that do not fit (see `list_insights`), and an exported context document carries the forms of the exported classes.
- The lists are capped at 300 items and 200 forms; the counts stay true totals.

Availability: not in the default tool set. It is the opt-in bundle `sap-b1` ("SAP Business One forms"): switch it on with `AICB_MCP_TOOLS=profile,sap-b1` in the server's environment (the active profile's tools plus this one; aicb 0.5.610.1 or later), or with an MCP profile that enables the bundle. `aicb init` and `server_info` offer the bundle where a solution has `.b1f` forms. Usable as a sub-query of `batch` where it is served.

## 9.2 Packing and exporting context

Four tools with overlapping purpose. The order below is the decision aid: read one symbol with `get_context`; read one symbol with a chosen environment with `explain_symbol`; bundle a task from a goal, read-only, with `pack_for_task`; bundle the same task edit-ready with `prepare_task`; render the whole solution with `export_markdown`. For a viewer rather than a model, `export_model` writes the solution's structure as a JSON file.

### `pack_for_task`

**Purpose.** Goal-driven context packing: given a natural-language task, seed on every symbol the goal names (type or method), expand the neighborhood, and return a token-budgeted AI-Builder-Markdown bundle with goal-aware trimming that keeps the most task-relevant methods when the budget is tight.

**When to use it.** You have a task description and want the relevant code in one answer, without the extra material `prepare_task` adds.

| Parameter | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `sessionId` | string | yes | - | The session id returned by `analyze_solution`. |
| `goal` | string | yes | - | The task description. Name the relevant types and methods in it, e.g. `refactor OrderService.Cancel and Validate`. A member written as `Type.Member` seeds that type's member only (a member the type inherits: the nearest base class or interface that declares it); a member qualified by something that is not a type (a variable, a namespace) is read as if it were written bare. |
| `budget` | integer | no | `null` | Token budget (floor 8000). Exact type names and exact method names with one owner are pinned; broad subword or ambiguous same-name families may be capped by closeness and in-slice fan-in. A leading comment discloses how many types were dropped. Omitted, the bundle renders against a ceiling: the active MCP profile's token budget, else about 10000 tokens. The budget covers the bundle; the session notes and a facet's trailer come on top. |
| `includeQualityMetrics` | boolean | no | `false` | When true, also emit the `<QUALITY_HOTSPOTS>` section plus `complexity=""` and `ce=""` attributes for the packed symbols. A type's afferent coupling (`ca=""`) counts the referencers in the whole solution, not only those in the bundle. |
| `lean` | boolean | no | `true` | Drop the repeated format-rules preamble and omit enabled-but-empty graph sections except `CLASS_DEPENDENCY_GRAPH`, which stays as `- none`; keeps the legends and all non-empty sections. Set `false` for the full AI-Builder-Markdown document. |
| `facet` | string | no | `null` | The task axis of this call: `General` (default), `Exploration`, `Refactoring`, `Debugging`, `Review`, `Testing`, `Documentation`, `Architecture`, `Performance`. The former name `slot` is still accepted. |

Note: `pack_for_task` always renders the lean bundle - its render deliberately stays template-free. The facet only appends a short work-style trailer with suggested next tools. For a template-shaped bundle, use `prepare_task`.

**Response.** The Markdown bundle. If the goal names no known symbol, the answer is an HTML comment that says so (`pack_for_task: goal mentions no known symbol - try naming a type or method`) rather than an empty document.

Note: on a multi-targeted solution, the bundle is deduplicated to one declaration per type, the newest target framework's where it has one - the same view `find_symbol` uses. A type only an older target framework declares is included, callers from every target framework count, and a type a source generator writes whole can be bundled; its code block says it has no source on disk.

Note: when several types share a name the goal names, every one of them renders. A same-named type that the ranking left out is not added.

Note: a member qualified by an interface (`IOrderService.Cancel`) also seeds that member on every production type that implements the interface - where an implementation inherits the member, on the base class that declares it. A class qualifier does not hand its interfaces on to other implementations. The goal's own names rank first; the seeds are capped at 24 declarations.

Note: the bundle renders as `get_context` does: a type the budget reduces to structure lists the signatures of the methods it does not render as method blocks; a goal naming an interface pulls its implementing types, for a generic interface also those that close it through a base class or another interface; and a partial type renders one block per project it is compiled into.

Availability: in the default tool set; usable as a sub-query of `batch`.

### `prepare_task`

**Purpose.** A task-ready context bundle: seed on the symbols the goal names, expand the neighborhood, and additionally add the test methods that cover those symbols plus one or two naming or file-convention siblings - the test, the factory, the validator you would otherwise miss. Prefer this over `pack_for_task` when you are about to edit, not just read.

| Parameter | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `sessionId` | string | yes | - | The session id returned by `analyze_solution`. |
| `goal` | string | yes | - | The task description; name the relevant types and methods in it. |
| `facet` | string | no | `null` | The task axis (same values as `pack_for_task`). On a server with a config DB - a plain `aicb mcp` resolves the standard one; `--db-path` names another - the facet's template shapes the render (`render: template`, the default); only a server without a config DB renders `lean`. A work-style trailer is always appended. |
| `budget` | integer | no | `null` | Token budget (floor 8000). Applies to both render paths. The goal-named seeds are always kept; the bundled covering tests and siblings are budget-bound and are dropped under a tight budget, with a leading comment naming the drops. Precedence: this parameter, then the MCP profile, then the template, then the global default. An explicit value is a ceiling, as the default is: the template render tolerates no overshoot over it unless the active MCP profile sets an overshoot percentage. Omitted, the bundle renders against a ceiling: the profile's token budget, else about 10000 tokens. |
| `includeTests` | boolean | no | `true` | Include the test methods that cover the seeded symbols. |
| `includeSiblings` | boolean | no | `true` | Include one or two naming or file-convention siblings of the seeded types. |
| `includeQualityMetrics` | boolean | no | `false` | Emit the `<QUALITY_HOTSPOTS>` section and `complexity=""`/`ce=""` attributes. Applies to the lean render path only; on a default server, which renders the template path, it has no effect. |
| `lean` | boolean | no | `true` | Lean slice on the lean render path. Ignored on the profile-aware slot-template render path, which the active profile controls; on a default server, which renders the template path, it has no effect. |

**Response.** The Markdown bundle, led by a one-line manifest so you can see what was covered - and what was not:

```
<!-- prepare_task | goal: "..." | seeds: ... | tests: ... | siblings: ... | render: template -->
```

`seeds` names the seeded symbols; a member bound to one type reads `Type.Member`. When the seed cap cut matching declarations, the segment ends in `(+N more matching declarations, capped at 24 - name one in the goal to seed it)`. The goal-naming rules of `pack_for_task` apply here too, including the seeds an interface-qualified member hands on to its implementations, and the covering tests follow the seed: a `Type.Member` seed bundles the tests of that type's member only.

Each bundled test carries its evidence tier, the `matchReason` that `find_tests_for` prints (`invokes`, `invokes-via`, `command`, `command-via`, `accesses`, `accesses-via`, `constructs`, `constructs-via`, `dispatch`, `dispatch-via`, `literal` or `name`; see its tier table), and the list is ordered strongest tier first, then by name. When no row in the list is strong evidence, the manifest says so (`none invokes or constructs the symbol`), and words a `literal` row apart from a name match: it writes a constant's text, which a change of the value fails, but shows no code that uses it ran. At most 40 covering tests are bundled per bundle; a cap is disclosed as `(+N more, capped)`, and when some of the tests found reach a seed only through an interface or abstract member it implements, the note adds how many of all found do: `(+N more, capped; X of Y reach a seed only through an interface or abstract member it implements)`. An axis that found nothing reads `(none)`. The `render` segment reads `template` on a server with a config DB, the default, and `lean` where no template renders; where the cause is known (no config DB, an unreadable one) it follows in parentheses.

When the template the render runs through sets `Expansion around the MCP start point`, the manifest adds `| seed expansion: <Name> (<id>)`; a strategy id that does not resolve adds `| seed expansion: '<id>' not found, the default ran`, and one that cannot be read `| seed expansion: '<id>' could not be read, the default ran`. Without the setting, both render paths grow the neighborhood around the seeds the same way. A running server reads a template change only after a restart.

Note: on a multi-targeted solution, the bundle is deduplicated to one declaration per type, the newest target framework's where it has one; a type only an older target framework declares is included, and a type a source generator writes whole can be bundled.

Note: when several types share a name the goal names, every one of them renders. A same-named type that the ranking left out is not added.

Note: on both render paths, a type the budget reduces to structure lists the signatures of every method it declares that does not already render as a method block (up to 80 lines, then `(+N more)`), and where quality metrics are rendered its `members` counts what the type declares in its project. On the template path, a type present in several projects (a linked file, a namesake, each target framework of a multi-targeted project) lists and counts only its own project's declaration in each block. On the lean path, the bundle also follows `get_context` for interfaces (implementing types pulled in, through a base class or another interface too) and for partial types (one block per project).

Availability: in the default tool set; not usable as a sub-query of `batch` (it is a heavyweight renderer).

### `export_markdown`

**Purpose.** Render the cached analysis of a session as AI-Builder-Markdown. No re-analysis - the answer is instant.

Note: this renders the whole solution. On a large codebase the default render is a multi-MB document that can exceed the response or token limit. For a bounded view prefer `architecture_overview` (whole-solution orientation, structural only, no per-type source) or `get_context` / `explain_symbol` (one symbol's world).

| Parameter | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `sessionId` | string | yes | - | The session id returned by `analyze_solution`. |
| `facet` | string | no | `null` | The task axis of this call (same nine values as `pack_for_task`). The facet picks the active MCP profile's matching template and appends a short work-style trailer. Unknown or empty falls back to `General`; a facet whose slot has no template assigned falls back to the active context template. The former name `slot` is still accepted. |
| `outputPath` | string | no | `null` | Absolute path to write the Markdown to (UTF-8, no BOM). When given, the tool writes the file and returns a short confirmation - `Wrote N chars of AI-Builder Markdown to '<path>'. ...` - instead of the full Markdown, so a large render does not flood the response. A missing target directory is created. |
| `format` | string | no | `null` | The inner notation of the rendered Markdown: `tag` (the established AI-Builder tag format) or `yaml` (idiomatic YAML - a lossless re-notation, not a different selection of content). An explicit value wins; when omitted, the active MCP profile's `OutputFormat` applies on a profile-aware server, otherwise `yaml`. The `.md` file extension is unchanged. |

Note: a `format` value that is neither `tag` nor `yaml` counts as omitted - the profile's format applies - and the answer starts with a note naming the ignored value (`Note: format '<value>' is not a known value ('tag' or 'yaml') and was ignored ...`).

Note: on a profile-aware server (a plain `aicb mcp`, which resolves the standard config DB, or one started with `--db-path`), the active MCP profile drives the render - the chosen facet's template (detail presets, graphs, line numbers, quality metrics) is used. Without a profile, the full default render is used.

Note: the work-style trailer is appended to the response only; it is never written into the `outputPath` file.

Note: a type of a multi-targeted project is written once, under the newest build that declares it, with a `TargetFrameworks:` line and a `<FRAMEWORK_DIFFERENCES>` block for the members not every build declares alike; the project block names its frameworks. A `delegate` declaration is written as its own block with `Kind: delegate` and a `Signature:` line (the declaration as `symbol_signature` shows it), without the base type the compiler adds; `META` counts delegates in a `Delegates` line, and `Classes` does not count them. In `format: tag`, every `<FILE>` entry of `AUXILIARY_FILES` and `BUILD_AND_UI_FILES` carries `body_lines="N"`, the number of lines of its body; the YAML notation carries an auxiliary file (`.props`, `.targets`, `global.json`, a README) as its exact text.

**Response.** The Markdown, or the short confirmation when `outputPath` is set.

Availability: in the default tool set; not usable as a sub-query of `batch` (it writes when `outputPath` is set).

### `export_model`

**Purpose.** Write the analyzed structure of a solution to one JSON file in the `codecivitas.model/0.1` format, for a viewer that reads it from disk. [CodeCivitas](https://github.com/gregordadera/CodeCivitas) shows a C# solution as a city you can walk through and reads exactly this file; any other viewer can read it too.

**When to use.** When a viewer needs the structure of a solution - projects, types, their relations and, on request, members, usage, notes, tests and quality facts - as a file rather than as answers to single questions. The tool writes only `outputPath`.

**Availability.** Opt-in: in the `model-export` bundle, together with `close_session`; not in the default pool. Switch it on with `AICB_MCP_TOOLS=profile,model-export` (the active profile's tools plus the two bundle tools; aicb 0.5.610.1 or later), with `AICB_MCP_TOOLS=lean,model-export` (the 72-tool lean core plus the two bundle tools, 74 in all; the only form aicb 0.5.600.1 reads) or with an MCP profile that enables the bundle; a server started with `AICB_MCP_TOOLS=model-export-only` or `model-export-live` serves it too (see "The export host sets" under "Overriding the tool set"). A call while the bundle is off is refused with the exact way to switch it on. Not usable as a sub-query of `batch` or `measure`.

**Parameters**

| Parameter | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `sessionId` | string | yes | - | The absolute `.sln`/`.slnx`/`.slnf` path of the solution (recommended: it names the same session in every server process, and is analyzed on first use), or a session id returned by `analyze_solution`. Alias: `solution`. |
| `outputPath` | string | yes | - | Absolute path of the JSON file; parent folders are created. A relative path is refused. An existing file is replaced only when it is empty or a model an export wrote; any other file stays and the call is refused with the code `foreign-file`. |
| `include` | string[] | no | none | Optional parts (see below). Absent or empty: none. An unknown value is refused with the list of known values (`Code: unknown-include`). |
| `keepFresh` | bool | no | `false` | Keep `outputPath` current after this call. A call for the same file without it, or with `false`, stops keeping it current. |
| `unlessRevision` | string | no | `""` | Skip the write when the session's current revision equals this value (from an earlier answer) and `outputPath` exists. Empty: always write. |
| `refactorLimit` | int | no | `50` | How many items the `refactorPriority` part writes at most; `0` writes every candidate. Ignored without that part. |

**What the file holds.** A `source` block (provider, provider version, solution path, revision, analysis time); `projects` (one per assembly with its target frameworks merged, its solution folder, whether it is a test project and whether it could be analyzed - Visual Basic and F# projects are listed as not analyzed); `types` (partial declarations merged with all their files and line ranges, kind, access, modifiers, outer type, generated parts, role and layer with where each value came from - a fact, a rule, inference or an explicit tag - and metrics: lines, members, methods, complexity, cognitive complexity); and `edges`, the relations between types of the kinds `call`, `inherit`, `use`, `inject` and `event`, one row per pair and kind with a count. Top-level statements appear as the compiler's `Program` type. Ids stay the same across exports of the same code, and a type's qualified name is the form `find_usages` accepts. A solution filter (`.slnf`) exports the solution it names; the paths in the file are then relative to that solution's folder, and a warning says so.

**Optional parts (`include`).**

| Part | Adds |
|---|---|
| `members` | Methods, properties, fields, events and indexers with kind, access, modifiers, file, line range, signature, qualified name (what `find_usages` takes), complexity and cognitive complexity (absent where not measured), overrides and implements (member ids). |
| `memberEdges` | The relations between members (implies `members`). |
| `memberEdgesCompact` | The same relations in a much smaller form: rows of positions in `members` (implies `members`). |
| `notes` | The code notes (`keep`, `caution`), every `<ai>` key of each type and member, `[Obsolete]` and TODO/HACK/FIXME/UNDONE comments, plus the note syntax and a line pattern a tool can use to find new notes without Roslyn. |
| `usage` | Per type and member whether the code is reachable: `unused`, `testsOnly` or `root`, with the entry kind of a root, how sure the verdict is, the reasons and the doubts (such as the name appearing in text or configuration, a host that scans for types, serialization, binding by name). Code without the field is used. Computed without the code notes. |
| `fingerprints` | Content hashes per file, type and member. |
| `references` | Packages, project references outside the solution and unresolved ones, from the restore. |
| `packageAudit` | The restore's NuGet audit per package (implies `references`). |
| `tests` | How tests reach each method. |
| `testedBy` | The tests that reach a type or member, capped (implies `members`), and `testedByTypes`: the test classes that reach it, each with `testType` and `methods` (how many of its tests reach the node), strongest reason first, up to 1000 per node (`testedByTypesTotal` counts them only where that cap cuts the list). An inherited test counts once for every non-abstract class that derives from its class, with that class as `testType`. |
| `summaries` | The first sentence of each XML documentation summary. |
| `semantics` | Domain, responsibility and context an author stated in an `<ai>` tag; a domain also from the domain map of the `.aicb.json` (see `apply_solution_config`). |
| `cycles` | Dependency cycles between types and between projects. |
| `returnsSemantic` | A method's kind: command, query, predicate and so on (implies `members`). |
| `attributes` | Attributes with arguments per type and member; the argument text is the tokens as written, comments left out, one space between tokens. |
| `refactorPriority` | Complex methods no test calls directly, riskiest first, at most `refactorLimit` (implies `members`). |
| `diagnostics` | Compiler diagnostics per file and type. This compiles every project in memory, which takes as long as a full compile. |
| `effects`, `effectsVia` | Side effects per member and type, own apart from inherited through calls; `effectsVia` adds, per inherited effect, the member it calls that brings it (implies `effects`, which implies `members`). |
| `lifecycle` | Per type who creates, injects, provides and references it, capped (implies `members`). |
| `injection` | Dependency-injection registrations with lifetime and site, and the implementations bound to each `inject` edge. |
| `insights` | The quality findings per type and member, triaged ones kept and marked (implies `members`). |
| `routes` | HTTP routes of controllers and minimal APIs with their authorization (implies `members`). Route and HTTP method attributes your solution declares itself are evaluated (not on a session restored from a snapshot, and not from referenced assemblies; the export says so), routes are read from base classes with the nearest winning, and routes in test projects are not listed; `prefixKnown: false` marks a prefix the export could not read. Authorization reads `[Authorize]` and `[AllowAnonymous]` along base classes and overridden methods (`basesRead: false` where a base not read could change it). |
| `layerRules` | The namespace rules the layers were judged by, and per type the rule that gave its layer. |

Without a part the file stays as it was: a part you do not ask for adds nothing.

**Current as of the call.** Before writing, the export compares the session with the source files on disk and re-analyzes what changed (`staleness` then says so); under the auto-refresh mode `off` it does not, so call `refresh_session` first there. A repeated export reuses the analysis and re-analyzes only what changed. `revision` names the analyzed state of the source files; `refresh_session` returns the same value. With `unlessRevision`, a call whose revision is unchanged writes nothing and answers `unchanged: true`; a server that has not loaded the solution yet decides that from the file and the disk without loading it (`loaded: false`).

**Keeping the file current.** `keepFresh: true` rewrites `outputPath` with the same parts after every later refresh of the session that changed its graph - a file watcher starts one after saves, once they pause - until a call for this file turns it off, or the session ends (`close_session` included). The answer's `keepFresh` reports the rewrites and the last failure.

**Response.** JSON: `outputPath`, `schema`, `revision`, `counts` (`projects`, `types`, `members`, `edges`, and `memberEdges` only when asked for), `warnings`, `parts` (what was written), `bytes` and `ms` (the write alone), and where they apply `unchanged`, `loaded` and `keepFresh` (`active`, `watching`, `rewrites`, `lastRewriteUtc`, `lastRewriteRevision`, `lastError`, `lastErrorUtc`, `note`). On an unchanged answer `counts` and `parts` come from the file's own head. `warnings` can name a sidecar the export could not read, a layer rule with an unusable `project`, a missing platform workload with the command that installs it (`Code: workload-missing`), and, for a `.slnf`, a solution sidecar the filter does not read.

**Notes and limits**

- **Safe target.** The file is replaced atomically (a temporary file, then a replace), so a reader never sees half a file, and a reader that holds the file open is waited for briefly. An export also removes temporary files a killed earlier write left beside the target. Because it replaces only an empty file or an earlier model, the tool is listed as not destructive, and a client that approves non-destructive local tools by itself calls it without asking.
- **Progress and cancelling.** A first analysis reports progress per document with a total, then the start of the write. Cancelling leaves the old file in place; an analysis that has started runs on for the next call.
- **Without a server.** `aicb call export_model --sln <solution> --arg outputPath=<file>` writes the same file from the command line.
- **Footprints.** With `AICB_FOOTPRINT_DIR` set, a viewer can also show what an agent looked at: every call that names a symbol is recorded with the model's ids, and every tool call as a start and an end on a timeline (see "Footprints" under "Environment variables").

## 9.3 Diff, review and change gates

### `semantic_diff`

**Purpose.** Diff two analyzed sessions structurally: added and removed types and, for types present in both, added and removed methods plus method-signature changes (return type, parameters, accessibility, `static`).

**When to use it.** Analyze the same solution twice - for example before and after a refactor - and compare the two states. Both arguments are session ids; analyze the two states first.

| Parameter | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `sessionA` | string | yes | - | The "left" (baseline) session. |
| `sessionB` | string | yes | - | The "right" (changed) session. |

**Response.**

| Field | Meaning |
|---|---|
| `addedTypes`, `removedTypes`, `changedTypes` | Each a capped envelope with `items`, `count`, `totalFound` and `truncated`; capped at 100 entries per list. |
| `changedTypes[].addedMethods`, `.removedMethods` | Method names added to or removed from a type that exists in both states. |
| `changedTypes[].changedMethodSignatures` | One entry per method whose signature changed, with `methodName`, `leftSignature`, `rightSignature` and the flags `returnTypeChanged`, `parametersChanged`, `accessibilityChanged`, `staticChanged`. |
| `totalChangeCount` | Sum of the three lists. |
| `isIdentical` | `true` when all three lists are empty. |
| `note` | Leads the answer when the two sides are one state - the same session twice, or two analyses of one solution with the same files and an empty diff: an empty diff there says nothing about a change. |

Note: types are matched by fully qualified identity, so two same-named types in different namespaces are distinguished, not conflated. A removed type whose simple name is ambiguous solution-wide is rendered by its full name. The diff is syntactic - it compares types, methods and signatures, not method bodies.

Availability: not in the default tool set - the default profile withholds the two-session comparison family from its tool menus. Expose it with the `Full Select` profile (`aicb mcp --mcp-profile mcp-profile/full`) or `AICB_MCP_TOOLS`. Not usable as a sub-query of `batch` (it needs two sessions).

### `diff_review`

**Purpose.** Review a change end to end in one call:

1. the structural diff of two analyzed sessions (before → after);
2. the blast radius of the added and changed types - for each, its fan-in usages, transitive change impact and risk, implementations, and covering tests (a type with no recorded user and risk `none` carries the same note as in `review_context`);
3. the introduced findings - the code-quality, design-smell and layer-violation findings that exist in "after" but not in "before" (a delta, so pre-existing debt is never blamed), with a `pass` / `warn` / `block` verdict.

It is the natural "review my change" bundle: `semantic_diff` plus `review_context` plus the introduced-findings delta.

| Parameter | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `sessionBefore` | string | yes | - | The "before" (baseline) session id. Must be live. |
| `sessionAfter` | string | yes | - | The "after" (changed) session id. Must be live. |
| `policy` | string | no | `null` (= `block_on_critical`) | `block_on_critical`, `block_on_warning` or `advisory`. An unknown policy is rejected, not silently treated as `advisory`. |
| `dbPath` | string | no | `null` | The active QualityProfile (producer thresholds and toggles) and the configured default layer profile of that database. Omitted: the server's default configuration database, else the default profile. |
| `recordRegressions` | boolean | no | `false` | When true, each introduced finding is also written to the database's triage log as a `regression` event on its `(producer, type, member)` scope. This is the one thing this tool does that is not read-only, which is why it is opt-in and off by default. |

Note: both sessions must be live. A session recalled from memory is rejected, because the findings delta needs equal-fidelity analysis on both sides - a recalled session lacks the live-only smell and metric facts, so a live-versus-recalled delta would falsely report all of the after state's live-only findings as introduced.

**The policy verdict.**

| Policy | Verdict |
|---|---|
| any | `pass` when no finding was introduced. |
| `advisory` | `warn` whenever a finding was introduced; never blocks. |
| `block_on_warning` | `block` when the highest introduced severity is warning or critical; otherwise `warn`. |
| `block_on_critical` (default) | `block` when the highest introduced severity is critical; otherwise `warn`. |

The findings delta honors the after session's explicit layer profile and its resolved test-detection profile; both delta sides are always generated under the same axes, so a configuration difference is never blamed as a code difference. Passing `dbPath` additionally unlocks that database's active QualityProfile and its configured default layer profile (per solution, then application-wide); an explicit layer profile passed to `analyze_solution` still wins.

**`recordRegressions` in detail.** When true, each introduced finding is recorded as a `regression` event in the database's triage log, so "this came back" survives a restart. At most one open regression is recorded per scope, so re-running the same review adds nothing. When no database is configured, or the database has never seen this solution, nothing is written - and the call still succeeds, with the reason in `regressionLog.skippedReason`; the solution row is never created here. You are asserting the direction: findings are recorded as introduced by `sessionBefore` → `sessionAfter`.

**Response.**

| Field | Meaning |
|---|---|
| `diff` | The structural diff, in the same shape as `semantic_diff` (each list capped at 100). |
| `changedSymbolReviews` | The blast-radius reviews, capped at 50 changed symbols; the envelope carries the true total and `truncated`. Each review has the fields of `review_context`. |
| `introducedFindings` | The gate verdict: `result`, `reason`, `policy` and `introduced`. |
| `regressionLog` | Present only when `recordRegressions: true` was passed: `recorded`, `alreadyOpen`, `skippedReason`. |
| `note` | Leads the answer when the two sides are one state, as in `semantic_diff`. |

The rows of `changedSymbolReviews` carry the disclosures of `review_context`: production implementers only (`testImplementationsFiltered`), `namesakes`, and the incomplete-run warning once, in the first row's `note`.

Availability: not in the default tool set; expose it with the `Full Select` profile or `AICB_MCP_TOOLS`. Not usable as a sub-query of `batch` (it needs two sessions).

### `review_context`

**Purpose.** Assemble review context for a set of changed symbols: for each symbol, its fan-in usages, the transitive change impact plus a risk level, the types that implement it (if it is an interface), and the test methods that likely cover it.

**When to use it.** Before reviewing or refactoring: pass the type and method names you touched - for example the symbols in a diff - and see blast radius and test coverage at a glance.

| Parameter | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `sessionId` | string | yes | - | The session id returned by `analyze_solution`. |
| `symbols` | array of strings | yes | - | The changed type or method names to assemble review context for: a type's simple name, or a member bare or as `Type.Member`, with a parameter list (`Type.Method(int, string)`) for one overload. A qualified type name whose simple name another type shares is answered for the named type alone, with a note. At least one is required. |

**Response.** One review per symbol, each with:

| Field | Meaning |
|---|---|
| `symbol` | The name you passed. |
| `note` | Present when the name resolved to nothing (the entry then carries no risk), or when the risk was graded on the direct fan-in or on the implementing types alone. A symbol that was found but has no recorded user and risk `none` also carries a note: that is no proof it is unused or safe to change (dependency injection, reflection, markup bindings and generated code leave no reference), with a pointer to `impact_of_change`. |
| `resolvedKind` | What the name resolved to: `type`, `method`, `property`, `field`, `event`, `enum_member`, `not_found`. |
| `directUsages` | Number of direct users or callers - the `directCount` of `impact_of_change`, one per declaration. |
| `transitiveImpact` | Number of dependents through chains - the `transitiveCount` of `impact_of_change`, one per declaration. |
| `risk` | `none`, `low`, `medium` or `high`, graded as `impact_of_change` grades it - test callers count toward the usage numbers but not toward the risk. |
| `implementations` | The production types implementing the symbol, when it is an interface - for a generic interface also those that get it through a base class or another interface - as `find_implementations` lists them by default. |
| `testImplementationsFiltered` | How many test-project implementers (test doubles) `implementations` left out. Omitted at 0. |
| `namesakes` | Present when the name stands for several declarations: the counts are their union, and this names them, as `find_usages` does. |
| `invokesTotal` | How many of the covering tests are strong matches. |
| `dispatchTotal` | How many reach the symbol through an interface or abstract member. Omitted at 0. |
| `literalTotal` | How many only write a constant's text in a string literal (the `literal` tier of `find_tests_for`). Omitted at 0. |
| `coveringTests` | The covering test methods, each with its evidence tier. |
| `coveringTestsTotal`, `coveringTestsTruncated` | The full number of covering tests, and whether the list was cut. |

Note: `coveringTests` is the `find_tests_for` list under the same contract - strongest evidence first - and `invokesTotal` names how many of them are strong. Ranking by position is therefore meaningful, and you can see where the evidence stops.

Note: the list is capped at 50 per symbol and keeps the 50 strongest rows: name guesses go first, strong rows too once there are more than 50. `invokesTotal`, `dispatchTotal` and `literalTotal` count the whole list and can exceed the rows shown; `coveringTestsTotal` minus the three is the number of name guesses. `find_tests_for` stops at the same 50, so narrow the symbol rather than re-query.

Note: when the risk stands only on the implementing types - no production code calls the interface or abstract member - the row's `note` says so with the same sentence `impact_of_change` puts in `riskBasis.note`. For a bare name several declarations share, the counts and lists are their union, and the row's `namesakes` says so. On an incomplete run, or one without restore output, the first row's `note` opens with the run's alarm, and every other row's `note` refers to it. For a qualified method, `directUsages` and `transitiveImpact` include callers credited through the interface or abstract members it implements.

Note: the response is ordered by symbol name, not by the order you passed the symbols. Index it by `symbol`, never by request position.

Note: under `AICB_MCP_TOOLS=model-export-live` the entries also carry the structure model's `typeId` and `memberId` (see `export_model`).

Availability: in the default tool set; not usable as a sub-query of `batch` (heavyweight renderer).

### `verify_claim`

**Purpose.** Verify a structured claim about a change by diffing two analyzed sessions (baseline → changed). Returns a verdict of `confirmed`, `refuted` or `indeterminate`, with a reason and evidence.

**When to use it.** To check a promise you or an agent made about a change - for example "this change adds no public API" - against the analyzed baseline and the analyzed result.

| Parameter | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `baselineSessionId` | string | yes | - | The baseline session (before the change). |
| `changedSessionId` | string | yes | - | The changed session (after the change). |
| `claimType` | string | yes | - | `no_new_api` or `symbol_removed_unused`. |
| `symbol` | string | no | `null` | Required for `symbol_removed_unused`: the symbol name the claim is about. A bare name or the qualified `Type.Member` form - the same strings `find_usages`, `impact_of_change` and `find_tests_for` resolve. |

**Claim types.**

- `no_new_api` - no types or methods were added and no method signature changed between the two states. The check is overload-aware: an added overload and a signature change on any overload are detected.
- `symbol_removed_unused` - the named symbol was removed and had no usages in the baseline's static fan-in graph.

Note - the scope of `no_new_api`: it is about additions and signature changes, so a removal does not refute it; a change set that only deletes public API is legitimately `confirmed`. Removals are therefore never silent: the reason states the boundary, and every removal the same diff records is listed as evidence, prefixed with `-`. For the removal question, ask `symbol_removed_unused`.

Note: the tool is conservative in both directions - what the diff cannot prove is never falsely confirmed and never falsely refuted. `indeterminate` is returned, with the cause named, for a name that resolves to nothing; for a property, field, event or enum member (the diff models types and methods only); and for the simple name of a removed type that the diff had to render by its full name because it is ambiguous - pass that full name instead. A removed method whose only baseline callers called an interface or abstract member it implemented (`find_usages`' `viaContract`) is `indeterminate` too, and the reason says whether that credit was exact. Baseline and changed must be two states: the same session twice (also an id and the solution path it was analyzed from), or two sessions of one solution with an equal file-set hash and an empty diff, answer `indeterminate`, and the reason says so and how to get two states (for example the old commit analyzed in a second worktree). An unsupported claim type also returns `indeterminate`.

For `symbol` with `symbol_removed_unused`: a namespace-qualified type name is accepted even when nothing was removed - this tool resolves it against the baseline's declared type identities, which the fan-in tools do not, and the answer then names the simple name to carry on with. A dotted name that no namespace declares stays unresolved rather than falling back to whatever type carries its last segment.

**Response.** `claim`, `verdict`, `reason`, `evidence` (the change list or the carriers the verdict rests on).

Availability: in the default tool set; not usable as a sub-query of `batch` (it needs two sessions).

### `evaluate_change_set`

**Purpose.** An advisory policy gate: which code-quality, design-smell and layer-violation findings would this edit introduce? Ask before writing it. Findings are a delta against the current session, so pre-existing debt is never blamed. The change set is applied as an in-memory overlay and the amended solution is re-analyzed; nothing is written to disk and the session is untouched.

| Parameter | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `sessionId` | string | yes | - | The baseline session id. |
| `changes` | array | yes | - | The proposed file changes (see below). At least one is required. |
| `policy` | string | no | `null` (= `block_on_critical`) | `block_on_critical`, `block_on_warning` or `advisory`. An unknown policy is rejected, not silently treated as `advisory`. |
| `dbPath` | string | no | `null` | The active QualityProfile (producer thresholds and toggles) and the configured default layer profile of that database. Omitted: the server's default configuration database, else the default profile. |
| `compile` | bool | no | `false` | Also compile the overlay: the projects of the changed files and every project depending on them, before and after the change, and report only the errors the edit introduces. It costs a compile of those projects twice. |

**The `changes` entries.** Each entry needs `filePath` (absolute, matching the analyzed documents) plus one of two content forms:

- **Anchor patch (preferred):** `oldText` and `newText` - the snippet being replaced and what it becomes. This is the shape an editor takes, and the payload is the size of the change, not of the file: the full file is rebuilt from the analyzed document. `operation` may be omitted and defaults to `modify`.
- **Full text:** `newContent` - the complete new file content - with `operation` set to `modify` or `add`. A `delete` entry takes neither content field.

Anchor patch rules:

- `oldText` must occur exactly once in the file. A missing or ambiguous anchor is an error, never a silently different edit.
- Line endings are reconciled for you.
- An empty `newText` deletes the snippet.

**The verdict.** `pass` / `warn` / `block`, following the same policy table as `diff_review`: no introduced finding is `pass`; `advisory` is `warn` whenever something is introduced and never blocks; `block_on_warning` blocks on a warning or critical; `block_on_critical` blocks on a critical.

**Response.** `result`, `reason`, `policy` and `introduced`. Each introduced finding carries `id` (the producer-level insight id), `detail` (the display line, metric included), `severity` and `locator` (the structured symbol reference for that line, when the producer emitted one). A finding whose detail line only gained or lost a marker (such as ` (throw helper)` in `list_insights`) is not a new finding.

**Compile check (`compile: true`).** The findings judge design, not whether the edit compiles. With `compile: true` the answer adds a `compile` block: `projectsCompiled`, `errorsBefore`, `introducedCount` and `introduced` (at most 30 listed, each with `id`, `message`, `project`, `file` and `line`). Errors the edit introduces make `result` `block` (`warn` under the `advisory` policy) and lead the `reason`; errors that existed before the edit are not blamed.

Note: the tool is advisory - an MCP tool cannot block. The real blocking gate is the CLI `--fail-on` option. `apply_change_set` is out of scope: this tool never applies your change.

Note: the tool reports an error for an unknown `operation`, a `filePath` that is not part of the analyzed solution, or a change that cannot be assigned to a target project.

Availability: in the default tool set; not usable as a sub-query of `batch` (it runs the heaviest re-analysis).

### `compare_public_api`

**Purpose.** Compare the public API surface of two compiled .NET assemblies - a baseline `.dll` and a current `.dll` - and report the breaking changes as CPxxxx diagnostics: removed types (CP0001), removed members (CP0002), changed signatures, reduced visibility, and similar.

**When to use it.** Before shipping a library version, to check whether the new build breaks consumers of the old one.

| Parameter | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `baselineDllPath` | string | yes | - | Absolute path to the baseline (old) assembly `.dll`. |
| `currentDllPath` | string | yes | - | Absolute path to the current (new) assembly `.dll`. |

No session and no solution is needed - both assemblies must be built.

Note: the tool runs the Microsoft `apicompat` command out of process. It must be installed as a local .NET tool in the repository the server runs in (`.config/dotnet-tools.json`); run `dotnet tool restore` once there. If a file is missing or the tool cannot run, the answer is an error, never a false "no breaks".

**Response.** `hasBreakingChanges`, `breakCount` and `breaks`, each break with `diagnosticId` and `message`.

Availability: not in the default tool set. Expose it by enabling the `api-surface` bundle in an MCP profile, or with `AICB_MCP_TOOLS`. Not usable as a sub-query of `batch`.

## 9.4 Insights

### `list_insights`

**Purpose.** List the code-quality, async and design-smell insights for a session - long methods, fat interfaces, unused types, missing async suffixes, many-parameter methods, and more. Each insight is aggregated per producer, with the count of its detail lines; `get_insight` lists the lines, and `list_insights` lists them too when it is scoped to files.

**When to use it.** As the entry point of a quality review: it tells you which kinds of findings exist for this solution and how many of each. With `files` set to the files a change touches, it is the review sweep: the findings about the types those files declare, with their lines.

| Parameter | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `sessionId` | string | yes | - | The session id returned by `analyze_solution`. |
| `dbPath` | string | no | `null` | The active QualityProfile (producer thresholds and toggles) and the configured default layer profile of that database. An explicit layer profile passed to `analyze_solution` wins over the database-configured one. Omitted: the server's default configuration database, else the default profile. |
| `files` | string array | no | `null` | C# files, each absolute or relative to the solution folder. The answer keeps the findings about the types these files declare and becomes an object (see "With `files`" below). Omitted or empty: the solution-wide array. |

**Response.** An array of summaries, one per producer that found something:

| Field | Meaning |
|---|---|
| `id` | The producer-level insight id, e.g. `quality-long-methods` - pass it to `get_insight`. |
| `featureId` | The feature identifier of the insight. |
| `title` | The producer's headline. |
| `severity` | `critical`, `warning`, `info` or `ok`. |
| `persistent` | `true` for reminder findings that are not removed by a dismissal. |
| `detailsCount` | Number of detail lines after filtering - all of them; `get_insight` lists the first 20. |
| `remediationCostMinutes` | The producer's cost estimate, when it has one. |
| `suggestion` | A short, concrete fix sentence, when the producer has one. |
| `suppressed` | How many detail lines were removed by triage, also beyond the first 20 findings; `null` when nothing was filtered. |
| `sharedTriageKeys` | `{keys, lines}` - lines that share a type and member name, which one suppression or dismissal silences together (overloads, same-named types, several kinds on one member). Absent when no key is shared. |

**With `files`.** The answer is an object `{files, notInSolution, insights}`. `files` lists the given files the solution holds, solution-relative; `notInSolution` the ones it does not (a deleted or non-C# file, a typo), as given - a path is never silently dropped. Each insight carries the fields above plus `details` and `detailLocators` (`{typeName, memberName}` per line): the lines about the types the files declare, up to 20, then a `(... and N more)` line; `detailsCount` counts the in-scope lines. `title`, `remediationCostMinutes` and `suppressed` stay whole-solution numbers, so `detailsCount` plus `suppressed` is not a split there. A line matches by the simple type name of its locator, so a same-named type elsewhere matches too; for a partial type, only the lines about the members the given file declares are kept; a line with no type locator is left out, and an insight about the solution as a whole (no lines) stays with `detailsCount` 0. A relative path is read against the solution folder, so pass absolute paths when your list comes from `git diff --name-only`, which prints paths relative to the repository root.

Note: this answer is triage-filtered on both axes. Findings the solution marked as intentional (a suppression, in the database or in the git-tracked `<Solution>.aicb.json` sidecar) and findings a user dismissed as seen (in the solution record, not the sidecar) are removed, and an insight whose findings are all gone does not appear at all.

Note: `suppressed` counts what both axes removed together, so it is not a count of sidecar entries. And `title` is producer text computed before filtering, so on a partially filtered insight it still names the pre-filter total - `detailsCount` plus `suppressed` are the real split.

Note: insights that depend on facts computed live during analysis (for example the unresolved-binding findings) are absent on a session recalled from a saved snapshot.

Note: in a SAP Business One add-on, the `design-sap-b1-form-item-mismatch` insight (warning) lists the `GetItem` / `GetSpecificItem` accesses that do not fit their form - a UID the form does not declare, or a cast to an interface the item's type does not have. `find_sap_form_items` shows each access with its form.

Note: the unused-type finding applies the type exemptions of `find_dead_code`, so a MEF part is not reported, and it judges static classes as `find_dead_code` does. The unused-code findings decide without code notes and then keep noted code apart, as `find_dead_code` does with `kept` (see "Code notes" there); the private dead-method finding names the types whose documentation comments name a method, and marks a method a reflection lookup can reach as `find_dead_code` marks it `namedByDynamicCall`. The unused-type finding (`design-unused-type`) marks a public type of a library project as `publicApi` and says that its zero users cover this solution only, and lists a dead older build of a multi-targeted type. The security-sensitive-call finding matches an extension method call under its declaring class as well as its receiver type, as `calls_external` does. The anti-pattern findings do not flag an `async void` method that a XAML view wires to an event, as `find_by_concurrency_risk` does not. The side-effect-concentration and security-sensitive-call findings judge methods only; the top-level-statement units that `calls_external` and `find_by_side_effects` list are not part of them.

Note: on a server without a config DB, and with no `dbPath`, the built-in default quality profile sets the thresholds and toggles. The answer then carries a `configDbNote` that says so, as a text block of its own after the array (with `files`, a member of the object); a staleness disclosure travels the same way after an array. With `aicb call`, a note that would follow the array goes to stderr, so stdout stays one JSON document.

Note: two markers can end a detail line. A layer-violation line whose target mostly creates or throws exceptions ends in ` (throw helper)`, and the finding's description counts such lines; a side-effect-concentration line of a method whose every effect comes from one callee ends in ` (inherits all from <method>)`. Counts and titles of both findings are unchanged. A method of a file several projects compile is listed once, and method lines can carry a parameter list or namespace to tell overloads and namesakes apart.

Note: the linq-in-loop finding does not report a query over the loop's own element; the missing-cancellation-token finding does not list a method that reads a token from its own instance; the event-subscription-concentration finding counts subscriptions, not event keys, and leaves out subscriptions on publishers the type creates and owns alone; complex-untested lists items whose test reach is unknown apart from the real gaps ("test reach unknown") and leaves them out of the remediation estimate.

Note: a client that cancels the call stops the work.

Availability: in the default tool set; usable as a sub-query of `batch`.

### `get_insight`

**Purpose.** Get the full detail of one insight by its id, including the per-item details list.

**When to use it.** After `list_insights` told you which producer found something, to see the individual findings.

| Parameter | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `sessionId` | string | yes | - | The session id returned by `analyze_solution`. |
| `insightId` | string | yes | - | The producer-level insight id, e.g. `quality-long-methods`. Discover the ids with `list_insights` or `list_insight_producers`. |
| `dbPath` | string | no | `null` | Same semantics as `list_insights`. |
| `maxDetails` | integer | no | `null` (= 20) | Cap on the returned details list. Raise it (for example to 200) for a full per-item drill-down; a `(... and N more)` marker still discloses any remainder beyond the value. Applies only to this call; omitted or `0` or less keeps the default cap of 20. |

Note: ids are case-sensitive. An unknown or misspelled id is rejected together with the known producer ids, so the error doubles as a did-you-mean list. A producer that is registered but found nothing in this session reports that explicitly - which is different from a typo, because `list_insights` lists only the producers that found something.

**Response.** The full insight: `id`, `featureId`, `title`, `description`, `actionLabel`, `severity`, `persistent`, `allowsPromptInput`, `secondaryActionLabel`, `details`, `remediationCostMinutes`, `suggestion`, `detailLocators` and `suppressedDetailCount`.

Note: triage-filtered like `list_insights`, on both axes. `suppressedDetailCount` reports the two axes added together, so it is not a count of sidecar entries. A producer silenced outright reports as "registered but 0 hits".

Note: without a config DB in force (no `dbPath`, and no default config DB on the server), a `configDbNote` member says that the built-in default quality profile judged.

Availability: in the default tool set; usable as a sub-query of `batch`.

### `list_insight_producers`

**Purpose.** List the registered insight producers (id, name, group). This is a static catalog - no session is needed.

**When to use it.** To look up the exact `insightId` values for `get_insight`, including producers that found nothing in the current session and therefore do not appear in `list_insights`.

**Parameters.** None.

**Response.** An array of entries with `id`, `name` and `group`, ordered by group and then by name. `id` is the stable insight id you pass to `get_insight`; `name` is the producer's implementation name.

Note: producers that need the solution database - the public-API breaking-changes and LLM-findings producers - and the auto-compression producer are not available in the MCP server, so they do not appear in this catalog.

Availability: not in the default tool set; expose it with the `Full Select` profile (`aicb mcp --mcp-profile mcp-profile/full`) or `AICB_MCP_TOOLS`. Usable as a sub-query of `batch` (it takes no session).

---

[&larr; 8 Tool reference: facts, dead code, metrics and patterns](08-tool-reference-facts-dead-code-metrics-and-patterns.md) &middot; [Contents](README.md) &middot; [10 Tool reference: snapshots, configuration, memory and wiring &rarr;](10-tool-reference-snapshots-configuration-memory-and-wiring.md)
