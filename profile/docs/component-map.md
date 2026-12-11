# Component Map

[← Back to Broiler Platform](https://github.com/Broiler-Platform)

Updated from the aggregate checkout on **2026-12-10**. The aggregate pins 33 `Broiler.*` component repositories as Git submodules (plus `broiler-platform.github.io`) and also owns `Broiler.Launcher`, integration tools, tests and BOSS. It is not itself a node here.

## Reading the graph

Arrows point from consumer to dependency. This is the union of declared references in component-owned product `.csproj` files, including conditional references and optional providers. It is not the dependency closure of every application build. Tests, samples, demos, benchmarks, documentation and tooling directories are excluded; nested submodule copies are not scanned. Package IDs are mapped to their owning component. References imported from props/targets and resolved NuGet transitive dependencies are outside this scan.

The [machine-readable snapshot](component-map.json) records source commits, tracked changes, project counts and reference evidence. Regenerate from the documentation repository with `python scripts/update-component-map.py D:/Broiler`. Working-tree project contents are used; this records declarations, not a successful build, package availability or release approval.

## Diagram

![Broiler component map](../component-map.png)

```mermaid
graph TD
    C0["Broiler.Broadplay"]
    C1["Broiler.Browser"]
    C3["Broiler.Cells"]
    C4["Broiler.Code"]
    C11["Broiler.Fond"]
    C20["Broiler.Mail"]
    C24["Broiler.Plate"]
    C32["Broiler.Writer"]
    C14["Broiler.Hosting"]
    C28["Broiler.UI.Extended"]
    C9["Broiler.Documents.Codecs"]
    C15["Broiler.HtmlBridge"]
    C10["Broiler.Documents.Codecs.Pdf"]
    C13["Broiler.HTML"]
    C18["Broiler.JSeal"]
    C29["Broiler.UI.Shell"]
    C8["Broiler.Documents"]
    C19["Broiler.Layout"]
    C27["Broiler.UI"]
    C31["Broiler.VM"]
    C12["Broiler.Graphics"]
    C16["Broiler.Input"]
    C17["Broiler.JS"]
    C2["Broiler.CSS"]
    C21["Broiler.Media"]
    C25["Broiler.RegEx"]
    C5["Broiler.DOM"]
    C6["Broiler.Data"]
    C7["Broiler.DateTime"]
    C22["Broiler.Native"]
    C23["Broiler.Net"]
    C26["Broiler.Terminal"]
    C30["Broiler.Unicode"]
    C0 --> C12
    C0 --> C14
    C0 --> C16
    C0 --> C21
    C0 --> C22
    C0 --> C27
    C0 --> C29
    C1 --> C2
    C1 --> C5
    C1 --> C10
    C1 --> C12
    C1 --> C13
    C1 --> C14
    C1 --> C15
    C1 --> C16
    C1 --> C17
    C1 --> C19
    C1 --> C22
    C1 --> C23
    C1 --> C27
    C1 --> C29
    C3 --> C8
    C3 --> C9
    C3 --> C10
    C3 --> C12
    C3 --> C14
    C3 --> C16
    C3 --> C21
    C3 --> C22
    C3 --> C27
    C3 --> C29
    C4 --> C12
    C4 --> C14
    C4 --> C16
    C4 --> C22
    C4 --> C27
    C4 --> C28
    C11 --> C12
    C11 --> C14
    C11 --> C22
    C11 --> C27
    C11 --> C29
    C20 --> C6
    C20 --> C12
    C20 --> C13
    C20 --> C14
    C20 --> C21
    C20 --> C22
    C20 --> C23
    C20 --> C27
    C20 --> C28
    C20 --> C29
    C24 --> C8
    C24 --> C9
    C24 --> C10
    C24 --> C12
    C24 --> C14
    C24 --> C16
    C24 --> C21
    C24 --> C22
    C24 --> C27
    C24 --> C28
    C24 --> C29
    C32 --> C8
    C32 --> C9
    C32 --> C10
    C32 --> C12
    C32 --> C14
    C32 --> C16
    C32 --> C21
    C32 --> C22
    C32 --> C27
    C32 --> C28
    C32 --> C29
    C14 --> C12
    C14 --> C16
    C14 --> C22
    C14 --> C27
    C14 --> C28
    C14 --> C29
    C28 --> C8
    C28 --> C9
    C28 --> C12
    C28 --> C27
    C9 --> C5
    C9 --> C8
    C9 --> C10
    C9 --> C12
    C9 --> C21
    C15 --> C2
    C15 --> C5
    C15 --> C17
    C15 --> C18
    C15 --> C19
    C15 --> C23
    C10 --> C8
    C10 --> C12
    C10 --> C21
    C13 --> C2
    C13 --> C5
    C13 --> C12
    C13 --> C19
    C13 --> C21
    C13 --> C23
    C18 --> C17
    C18 --> C31
    C29 --> C12
    C29 --> C16
    C29 --> C27
    C8 --> C12
    C19 --> C2
    C19 --> C5
    C19 --> C12
    C19 --> C21
    C27 --> C12
    C27 --> C16
    C31 --> C17
    C31 --> C22
    C31 --> C30
    C12 --> C21
    C12 --> C22
    C16 --> C21
    C16 --> C22
    C17 --> C25
    C17 --> C30
    C2 --> C5
    C21 --> C22
    C25 --> C30
```

## Dependencies in both directions

Levels are computed as the longest dependency path to a leaf. An isolated node means no cross-component reference was found in this scan; it does not mean no implementation exists.

| Level | Component | Depends on | Used by |
|---:|---|---|---|
| 8 | **Broiler.Broadplay** | `Broiler.Graphics`, `Broiler.Hosting`, `Broiler.Input`, `Broiler.Media`, `Broiler.Native`, `Broiler.UI`, `Broiler.UI.Shell` | — |
| 8 | **Broiler.Browser** | `Broiler.CSS`, `Broiler.DOM`, `Broiler.Documents.Codecs.Pdf`, `Broiler.Graphics`, `Broiler.HTML`, `Broiler.Hosting`, `Broiler.HtmlBridge`, `Broiler.Input`, `Broiler.JS`, `Broiler.Layout`, `Broiler.Native`, `Broiler.Net`, `Broiler.UI`, `Broiler.UI.Shell` | — |
| 8 | **Broiler.Cells** | `Broiler.Documents`, `Broiler.Documents.Codecs`, `Broiler.Documents.Codecs.Pdf`, `Broiler.Graphics`, `Broiler.Hosting`, `Broiler.Input`, `Broiler.Media`, `Broiler.Native`, `Broiler.UI`, `Broiler.UI.Shell` | — |
| 8 | **Broiler.Code** | `Broiler.Graphics`, `Broiler.Hosting`, `Broiler.Input`, `Broiler.Native`, `Broiler.UI`, `Broiler.UI.Extended` | — |
| 8 | **Broiler.Fond** | `Broiler.Graphics`, `Broiler.Hosting`, `Broiler.Native`, `Broiler.UI`, `Broiler.UI.Shell` | — |
| 8 | **Broiler.Mail** | `Broiler.Data`, `Broiler.Graphics`, `Broiler.HTML`, `Broiler.Hosting`, `Broiler.Media`, `Broiler.Native`, `Broiler.Net`, `Broiler.UI`, `Broiler.UI.Extended`, `Broiler.UI.Shell` | — |
| 8 | **Broiler.Plate** | `Broiler.Documents`, `Broiler.Documents.Codecs`, `Broiler.Documents.Codecs.Pdf`, `Broiler.Graphics`, `Broiler.Hosting`, `Broiler.Input`, `Broiler.Media`, `Broiler.Native`, `Broiler.UI`, `Broiler.UI.Extended`, `Broiler.UI.Shell` | — |
| 8 | **Broiler.Writer** | `Broiler.Documents`, `Broiler.Documents.Codecs`, `Broiler.Documents.Codecs.Pdf`, `Broiler.Graphics`, `Broiler.Hosting`, `Broiler.Input`, `Broiler.Media`, `Broiler.Native`, `Broiler.UI`, `Broiler.UI.Extended`, `Broiler.UI.Shell` | — |
| 7 | **Broiler.Hosting** | `Broiler.Graphics`, `Broiler.Input`, `Broiler.Native`, `Broiler.UI`, `Broiler.UI.Extended`, `Broiler.UI.Shell` | `Broiler.Broadplay`, `Broiler.Browser`, `Broiler.Cells`, `Broiler.Code`, `Broiler.Fond`, `Broiler.Mail`, `Broiler.Plate`, `Broiler.Writer` |
| 6 | **Broiler.UI.Extended** | `Broiler.Documents`, `Broiler.Documents.Codecs`, `Broiler.Graphics`, `Broiler.UI` | `Broiler.Code`, `Broiler.Hosting`, `Broiler.Mail`, `Broiler.Plate`, `Broiler.Writer` |
| 5 | **Broiler.Documents.Codecs** | `Broiler.DOM`, `Broiler.Documents`, `Broiler.Documents.Codecs.Pdf`, `Broiler.Graphics`, `Broiler.Media` | `Broiler.Cells`, `Broiler.Plate`, `Broiler.UI.Extended`, `Broiler.Writer` |
| 5 | **Broiler.HtmlBridge** | `Broiler.CSS`, `Broiler.DOM`, `Broiler.JS`, `Broiler.JSeal`, `Broiler.Layout`, `Broiler.Net` | `Broiler.Browser` |
| 4 | **Broiler.Documents.Codecs.Pdf** | `Broiler.Documents`, `Broiler.Graphics`, `Broiler.Media` | `Broiler.Browser`, `Broiler.Cells`, `Broiler.Documents.Codecs`, `Broiler.Plate`, `Broiler.Writer` |
| 4 | **Broiler.HTML** | `Broiler.CSS`, `Broiler.DOM`, `Broiler.Graphics`, `Broiler.Layout`, `Broiler.Media`, `Broiler.Net` | `Broiler.Browser`, `Broiler.Mail` |
| 4 | **Broiler.JSeal** | `Broiler.JS`, `Broiler.VM` | `Broiler.HtmlBridge` |
| 4 | **Broiler.UI.Shell** | `Broiler.Graphics`, `Broiler.Input`, `Broiler.UI` | `Broiler.Broadplay`, `Broiler.Browser`, `Broiler.Cells`, `Broiler.Fond`, `Broiler.Hosting`, `Broiler.Mail`, `Broiler.Plate`, `Broiler.Writer` |
| 3 | **Broiler.Documents** | `Broiler.Graphics` | `Broiler.Cells`, `Broiler.Documents.Codecs`, `Broiler.Documents.Codecs.Pdf`, `Broiler.Plate`, `Broiler.UI.Extended`, `Broiler.Writer` |
| 3 | **Broiler.Layout** | `Broiler.CSS`, `Broiler.DOM`, `Broiler.Graphics`, `Broiler.Media` | `Broiler.Browser`, `Broiler.HTML`, `Broiler.HtmlBridge` |
| 3 | **Broiler.UI** | `Broiler.Graphics`, `Broiler.Input` | `Broiler.Broadplay`, `Broiler.Browser`, `Broiler.Cells`, `Broiler.Code`, `Broiler.Fond`, `Broiler.Hosting`, `Broiler.Mail`, `Broiler.Plate`, `Broiler.UI.Extended`, `Broiler.UI.Shell`, `Broiler.Writer` |
| 3 | **Broiler.VM** | `Broiler.JS`, `Broiler.Native`, `Broiler.Unicode` | `Broiler.JSeal` |
| 2 | **Broiler.Graphics** | `Broiler.Media`, `Broiler.Native` | `Broiler.Broadplay`, `Broiler.Browser`, `Broiler.Cells`, `Broiler.Code`, `Broiler.Documents`, `Broiler.Documents.Codecs`, `Broiler.Documents.Codecs.Pdf`, `Broiler.Fond`, `Broiler.HTML`, `Broiler.Hosting`, `Broiler.Layout`, `Broiler.Mail`, `Broiler.Plate`, `Broiler.UI`, `Broiler.UI.Extended`, `Broiler.UI.Shell`, `Broiler.Writer` |
| 2 | **Broiler.Input** | `Broiler.Media`, `Broiler.Native` | `Broiler.Broadplay`, `Broiler.Browser`, `Broiler.Cells`, `Broiler.Code`, `Broiler.Hosting`, `Broiler.Plate`, `Broiler.UI`, `Broiler.UI.Shell`, `Broiler.Writer` |
| 2 | **Broiler.JS** | `Broiler.RegEx`, `Broiler.Unicode` | `Broiler.Browser`, `Broiler.HtmlBridge`, `Broiler.JSeal`, `Broiler.VM` |
| 1 | **Broiler.CSS** | `Broiler.DOM` | `Broiler.Browser`, `Broiler.HTML`, `Broiler.HtmlBridge`, `Broiler.Layout` |
| 1 | **Broiler.Media** | `Broiler.Native` | `Broiler.Broadplay`, `Broiler.Cells`, `Broiler.Documents.Codecs`, `Broiler.Documents.Codecs.Pdf`, `Broiler.Graphics`, `Broiler.HTML`, `Broiler.Input`, `Broiler.Layout`, `Broiler.Mail`, `Broiler.Plate`, `Broiler.Writer` |
| 1 | **Broiler.RegEx** | `Broiler.Unicode` | `Broiler.JS` |
| 0 | **Broiler.DOM** | — | `Broiler.Browser`, `Broiler.CSS`, `Broiler.Documents.Codecs`, `Broiler.HTML`, `Broiler.HtmlBridge`, `Broiler.Layout` |
| 0 | **Broiler.Data** | — | `Broiler.Mail` |
| 0 | **Broiler.DateTime** | — | — |
| 0 | **Broiler.Native** | — | `Broiler.Broadplay`, `Broiler.Browser`, `Broiler.Cells`, `Broiler.Code`, `Broiler.Fond`, `Broiler.Graphics`, `Broiler.Hosting`, `Broiler.Input`, `Broiler.Mail`, `Broiler.Media`, `Broiler.Plate`, `Broiler.VM`, `Broiler.Writer` |
| 0 | **Broiler.Net** | — | `Broiler.Browser`, `Broiler.HTML`, `Broiler.HtmlBridge`, `Broiler.Mail` |
| 0 | **Broiler.Terminal** | — | — |
| 0 | **Broiler.Unicode** | — | `Broiler.JS`, `Broiler.RegEx`, `Broiler.VM` |

## Dependency counts

Counts are distinct component edges, not package or assembly counts.

| Component | Consumers (fan-in) | Dependencies (fan-out) |
|---|---:|---:|
| Broiler.Graphics | 17 | 2 |
| Broiler.Native | 13 | 0 |
| Broiler.Media | 11 | 1 |
| Broiler.UI | 11 | 2 |
| Broiler.Input | 9 | 2 |
| Broiler.Hosting | 8 | 6 |
| Broiler.UI.Shell | 8 | 3 |
| Broiler.DOM | 6 | 0 |
| Broiler.Documents | 6 | 1 |
| Broiler.Documents.Codecs.Pdf | 5 | 3 |
| Broiler.UI.Extended | 5 | 4 |
| Broiler.CSS | 4 | 1 |
| Broiler.Documents.Codecs | 4 | 5 |
| Broiler.JS | 4 | 2 |
| Broiler.Net | 4 | 0 |
| Broiler.Layout | 3 | 4 |
| Broiler.Unicode | 3 | 0 |
| Broiler.HTML | 2 | 6 |
| Broiler.Data | 1 | 0 |
| Broiler.HtmlBridge | 1 | 6 |
| Broiler.JSeal | 1 | 2 |
| Broiler.RegEx | 1 | 1 |
| Broiler.VM | 1 | 3 |
| Broiler.Broadplay | 0 | 7 |
| Broiler.Browser | 0 | 14 |
| Broiler.Cells | 0 | 10 |
| Broiler.Code | 0 | 6 |
| Broiler.DateTime | 0 | 0 |
| Broiler.Fond | 0 | 5 |
| Broiler.Mail | 0 | 10 |
| Broiler.Plate | 0 | 11 |
| Broiler.Terminal | 0 | 0 |
| Broiler.Writer | 0 | 11 |

## Important boundaries

- JSEAL contracts are engine-neutral; `Broiler.JSeal.BroilerJs` and `Broiler.JSeal.Vm` provide engine-specific implementations. A component-level arrow from JSEAL to an engine describes a provider, not the contracts assembly.
- The Browser's VM configurations select an optional VM scripting provider. HtmlBridge's DOM binding still reaches Broiler.JS; selecting the VM does not remove that dependency.
- Broiler.VM contains core, JavaScript and WebAssembly profile projects and native artifact execution work. Its VM-0 through VM-7 milestones remain in progress and unaccepted; implementation does not establish supported deployment or human approval.
- Broiler.Fond has an in-progress finance kernel and synthetic protocol fixtures. Its application and authenticated banking capabilities remain under development.

See [Architecture](architecture.md), [Status](status.md), and [Native Compilation](native-compilation.md).
