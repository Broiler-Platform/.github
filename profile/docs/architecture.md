# Architecture and Deployment

[← Back to Broiler Platform](https://github.com/Broiler-Platform)

Updated against the aggregate checkout on **10 December 2026**.

## Repository and build model

The [Broiler aggregate](https://github.com/Broiler-Platform/Broiler) pins 33 `Broiler.*` component repositories as Git submodules (plus `broiler-platform.github.io`). It also owns `Broiler.Launcher` (the Broiler Platform Suite Launcher), cross-component integration, validation tools, the `Broiler.DependencyGraph` analyzer, and the Broiler Office Standalone Server (BOSS). Component repositories own their application or library code, solutions, tests and workflows.

Cross-component product dependencies in the current scan use NuGet package references; projects within a component use project references. The [Component Map](component-map.md) is generated from component-owned tracked product project files and includes optional and conditional references. Its 128 component edges form an acyclic graph. This declaration graph does not establish that every package has been published or that every configuration has passed validation.

## Shared stacks

```mermaid
flowchart TD
    Browser[Browser] --> Bridge[HtmlBridge]
    Browser --> HTML[HTML]
    Browser --> Pdf[Documents.Codecs.Pdf]
    Browser --> JS[Broiler.JS]
    Mail[Mail] --> HTML
    Mail --> Data[Broiler.Data]
    Bridge --> Seam[JSEAL]
    Seam --> JS
    Seam --> VM[Broiler.VM: in progress and unaccepted]
    Bridge --> JS
    Bridge --> Layout[CSS / Layout]
    HTML --> Layout
    Layout --> DOM[Broiler.DOM]
    Writer[Writer / Plate / Cells] --> Docs[Documents / Codecs / Codecs.Pdf]
    Docs -->|Codecs| DOM
    CodeMail[Code / Mail / Writer / Plate] --> UIExt[UI.Extended: RichEdit / CodeEditor / FormatCodeView]
    UIExt --> Docs
    UIExt --> UI[Broiler.UI]
    Apps[All 8 applications] --> Hosting[Broiler.Hosting]
    Hosting --> UI
    Hosting --> UIShell[Broiler.UI.Shell]
    Hosting --> UIExt
    UIShell --> UI
    Hosting --> Base[Graphics / Input / Media / Native]
    UI --> Base
    UIShell --> Base
    UIExt --> Base
    Docs --> Base
    HTML --> Base
    Layout --> Base
    VM --> Base
```

This is a conceptual overview; the [Component Map](component-map.md) records every direct reference. The browser and office paths share UI, hosting, document, and device infrastructure. Document functionality is split between the format-independent core (`Broiler.Documents`), format codecs (`Broiler.Documents.Codecs`), and PDF codecs (`Broiler.Documents.Codecs.Pdf`); `Broiler.Documents` core depends only on `Broiler.Graphics`, while `Broiler.Documents.Codecs` also uses `Broiler.DOM` for HTML document serialization. The UI layer is split between the core/standard toolkit (`Broiler.UI`), extended editor controls (`Broiler.UI.Extended`), and shell dialogs (`Broiler.UI.Shell`); `Broiler.Hosting` sits above all three UI components, while `Broiler.UI` and `Broiler.UI.Shell` have no document-layer dependency. `Broiler.Data` provides a fully managed key-value, table, SQL, and ADO.NET storage engine currently consumed by `Broiler.Mail`.

JSEAL separates engine-neutral contracts from engine providers. `Broiler.JSeal` has no package or project references; `Broiler.JSeal.BroilerJs` and `Broiler.JSeal.Vm` implement its contracts. Browser VM configurations select the optional VM scripting provider, but `Broiler.Browser` and HtmlBridge's DOM binding still reach `Broiler.JS`. Choosing the VM does not remove the existing engine from that closure.

Broiler.Hosting provides shared operating-system integration, including windowing, clipboard, DPI and theme handling across Windows, Linux, Android, and WebAssembly. Native platform bindings live in `Broiler.Native`; managed engines still rely on operating-system services through these boundaries.

## Application heads

| Application | Windows | Linux | Android | WebAssembly |
|---|---|---|---|---|
| Browser | Head | Head | Head | — |
| Writer | Head | Head | Head | Head, served by BOSS / website |
| Plate | Head | Head | — | Head, served by BOSS / website |
| Cells | Head | Head | Head | Head, served by BOSS / website |
| Mail | Head | Placeholder (`Broiler.Mail.Linux` stub; included in All-In-One Linux host; standalone deferred to Preview 1) | Head | — |
| Broadplay | Head (Media Foundation playback) | Head (media inspection) | — | Head (media inspection) |
| Code | Head | Head | — | — |
| Launcher (`Broiler.Launcher`) | Head (NativeAOT + All-In-One) | Head (NativeAOT + All-In-One) | — | Head, served by BOSS / website |

A head's presence is implementation evidence, not platform acceptance. Android physical-device and accessibility validation remains component-specific. `Broiler.Fond` is an experimental application under development with a finance kernel and a cross-platform `Broiler.UI` desktop host targeting Windows, Linux, and macOS; it is excluded from the Broiler Platform Suite (Bluebird) and is not a supported banking client.

## Browser deployment and self-hosting

```mermaid
flowchart LR
    Server[Your server: ASP.NET Core / Kestrel / BOSS] --> Assets[WebAssembly assets: Launcher, Writer, Cell, Plate]
    Assets --> Browser[User browser]
```

BOSS (`Broiler.Office.Server`) hosts the published WebAssembly bundles for the Launcher (`/`), Writer (`/writer/`), Cell (`/cell/`), and Plate (`/plate/`). Browser WebAssembly deployment and a WebAssembly guest executed by `Broiler.VM` are distinct mechanisms. See [Native Compilation](native-compilation.md).

Open source components, explicit composition and self-hosting keep the infrastructure inspectable and replaceable. Public APIs and behavior remain preview surfaces. Component human-review records and support ledgers determine release acceptance.

See [Component Map](component-map.md), [Status and Roadmap](status.md), and [Engineering Principles](principles.md).
