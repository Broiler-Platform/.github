# Broiler Platform

> **Browser and Office Infrastructure in Intermediate Language with Enhanced Reliability**

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](https://github.com/Broiler-Platform/.github/blob/main/LICENSE)
[![Releases](https://img.shields.io/badge/releases-per%20application-brightgreen.svg)](#getting-started)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20Linux%20%7C%20Android%20%7C%20WebAssembly-lightgrey.svg)](https://github.com/Broiler-Platform/.github/blob/main/profile/docs/architecture.md)

Broiler is an open-source software platform exploring a deliberately ambitious question:

> **Can modern browser and office applications be built entirely in managed .NET?**

No Chromium. No embedded WebView. No native browser engine. Just managed .NET, modular architecture, open standards, automated verification, AI-assisted engineering, and human review.

Broiler is **not** a wrapper around an existing browser or office stack. It is a reusable platform for building browsers, office applications, document software, and future web-enabled tools on top of a shared managed runtime — built around a simple idea:

> Important application infrastructure should remain understandable, inspectable, portable, and replaceable.

> [!NOTE]
> Broiler is under active development and is **not yet intended for production use**.

---

## Platform Snapshot

| Component | Status |
|-----------|--------|
| Standards verification | Test262, WPT and reftest tooling; current figures require revision-linked evidence ([status](https://github.com/Broiler-Platform/.github/blob/main/profile/docs/status.md)) |
| Supported Platforms | Windows, Linux, Android, WebAssembly |
| Applications | Browser, Mail, Writer, Plate, Cells, Broadplay, Code *(plus Suite Launcher, and Fond under development)* |
| Reference Deployment | **Broiler Platform Suite (Bluebird)** Launcher (`Broiler.Launcher` — Offline & Online bundles, All-In-One `Broiler.Office`) and **BOSS** |
| Document Formats | RTF, DOC, DOCX, ODT, HTML, Markdown, CSV, TSV, XLSX, XLS, ODS, PDF *(preview subset)* |
| Native Compilation | Writer *(win-x64, linux-x64)*, Plate *(win-x64, linux-x64)*, Cells *(win-x64, linux-x64)*, Broadplay *(win-x64)*, and Launcher / All-In-One *(win-x64, linux-x64)* publish paths use **NativeAOT**; Mail *(win-x64, win-arm64)* validation packaging uses **NativeAOT**; Browser and Code ship JIT single-file or framework-dependent |
| Repository Layout | 33 `Broiler.*` component submodules (plus the `broiler-platform.github.io` submodule, and in-tree `Broiler.Launcher` and `Broiler.Office.Server`) — applications, shared libraries, and extracted/database components ([Component Map](https://github.com/Broiler-Platform/.github/blob/main/profile/docs/component-map.md)) |

---

## Architecture at a Glance

The aggregate checkout pins 33 `Broiler.*` component repositories as Git submodules (plus `broiler-platform.github.io`) and owns `Broiler.Launcher`, integration tooling, tests and BOSS. Components consume one another through NuGet packages, with project references within each repository. The generated map contains **33 components and 128 declared dependency edges**, including optional and conditional paths, as of **10 December 2026**.

```mermaid
flowchart TD
    Apps[Browser / Mail / Writer / Plate / Cells / Broadplay / Code / Fond] --> Hosting[Broiler.Hosting]
    Apps --> UI[Broiler.UI / UI.Shell]
    Apps --> UIExt[Broiler.UI.Extended]
    Apps --> Docs[Documents / Codecs / Codecs.Pdf]
    Apps --> Web[HtmlBridge / HTML / CSS / DOM / Layout]
    Apps --> Data[Broiler.Data]
    Hosting --> UI
    Hosting --> UIExt
    UIExt --> UI
    UIExt --> Docs
    Docs -->|Broiler.DOM| Web
    Web --> Engines[JSEAL providers: Broiler.JS and Broiler.VM]
    Hosting --> Devices[Graphics / Input / Media / Native]
    UI --> Devices
    UIExt --> Devices
    Docs --> Devices
    Web --> Devices
    Engines --> Devices
```

This is a conceptual overview; direct references, scan scope and source evidence are in the component map. Broiler.VM and Fond have implementation work but retain acceptance gates.

The full wiring — who depends on whom, in both directions — is in the
**[Component Map](https://github.com/Broiler-Platform/.github/blob/main/profile/docs/component-map.md)**.

[![Broiler component map](https://raw.githubusercontent.com/Broiler-Platform/.github/main/profile/component-map.png)](https://github.com/Broiler-Platform/.github/blob/main/profile/docs/component-map.md)

### Applications

| Application | What it is | Heads |
|-------------|------------|-------|
| **Broiler Browser** | Reference browser — the full web stack end to end | Windows, Linux, Android |
| **Broiler Mail** | Mail client — durable offline mail (`Broiler.Data`), IMAP/SMTP reading and composition, and in-process HTML preview; provider acceptance and renderer isolation remain open | Windows, Android *(standalone Linux GUI deferred to Preview 1; included in All-In-One Linux build)* |
| **Broiler Writer** | Word processor and reference office application — RTF, DOC, DOCX, ODT, HTML, Markdown, and PDF open *(Windows/Linux)* | Windows, Linux, Android, WebAssembly |
| **Broiler Plate** | Read-only document and graphics viewer with folder thumbnail gallery *(RTF, DOCX, HTML, Markdown, PDF, PNG/JPEG/GIF/BMP/TIFF/WebP)* | Windows, Linux, WebAssembly |
| **Broiler Cells** | Cross-platform spreadsheet — multi-sheet 100 × 100 grids, formulas (`SUM`, `AVERAGE`, `IF`), formatting/borders, sorting/filtering, XLSX/ODS/XLS/CSV/TSV/Markdown/HTML/PDF export | Windows, Linux, Android, WebAssembly |
| **Broiler Broadplay** | Audio and video player — Media Foundation playback on Windows; media inspection on Linux and WebAssembly | Windows, Linux, WebAssembly |
| **Broiler Code** | Code editor with C# language services (Roslyn) and a content-based human-review (`Hairs`) workspace | Windows, Linux |
| **Broiler Fond** | Privacy-first multibank FinTS client *(Milestone 1 in progress; excluded from Bluebird suite)* | Desktop (`Broiler.UI` host) |
| **Broiler Platform Suite Launcher** | Entry point to the **Bluebird** suite (`Browser`, `Mail`, `Writer`, `Plate`, `Cells`; excludes `Fond` and `Code`) — formerly *Broiler Office (Launcher)*; handles Offline & Online bundles, All-In-One NativeAOT (`Broiler.Office`), installation, updates, BOSS start/stop and settings *(unsigned in Preview 0)* | Windows, Linux, WebAssembly |
| **BOSS** | Broiler Office Standalone Server — hosts the WebAssembly Launcher (`/`), Writer (`/writer/`), Cell (`/cell/`), and Plate (`/plate/`) via ASP.NET Core | self-hosted |

---

## Enhanced Reliability

The **"Enhanced Reliability"** part of the name reflects the project's engineering philosophy.

```text
Managed .NET
+ Modular Architecture
+ Open Standards
+ AI-Assisted Engineering
+ Human Review
+ Automated Verification
--------------------------------------------------
= Enhanced Reliability
```

AI can generate code rapidly. Reliable browser and office infrastructure requires considerably more. Broiler therefore combines AI-assisted development with modular design, standards compliance, automated verification, and human review.

Each part of that formula is described in [Engineering Principles](https://github.com/Broiler-Platform/.github/blob/main/profile/docs/principles.md).

---

## Documentation

| Document | Contents |
|----------|----------|
| [Status and Roadmap](https://github.com/Broiler-Platform/.github/blob/main/profile/docs/status.md) | What works today, what is in progress, what comes next |
| [Architecture and Deployment](https://github.com/Broiler-Platform/.github/blob/main/profile/docs/architecture.md) | Platform layers, desktop/mobile/web, self-hosting, open infrastructure |
| [Component Map](https://github.com/Broiler-Platform/.github/blob/main/profile/docs/component-map.md) | Every component, what it owns, and what it depends on — in both directions |
| [Engineering Principles](https://github.com/Broiler-Platform/.github/blob/main/profile/docs/principles.md) | Managed .NET, standards first, security, modularity, AI + human review |
| [Why Broiler](https://github.com/Broiler-Platform/.github/blob/main/profile/docs/why-broiler.md) | Why the platform exists, why .NET, why another browser and office |
| [Project Story](https://github.com/Broiler-Platform/.github/blob/main/profile/docs/project-story.md) | How Broiler started, and acknowledgements |
| [Native Compilation](https://github.com/Broiler-Platform/.github/blob/main/profile/docs/native-compilation.md) | NativeAOT: self-contained native binaries, and what that constrains |
| [Current Preview](https://github.com/Broiler-Platform/.github/blob/main/profile/docs/screenshots.md) | Screenshots of the browser, the writer, and standards tests |

---

## Getting Started

Each application releases on its own schedule, from its own repository, and the **Broiler Platform Suite (Bluebird)** packages the five suite products (`Browser`, `Mail`, `Writer`, `Plate`, `Cells`) with the NativeAOT Launcher:

| Application | Latest preview | Builds |
|---|---|---|
| **Broiler Platform Suite (Bluebird)** | [Suite repository](https://github.com/Broiler-Platform/Broiler) | `win-x64` and `linux-x64` Offline & Online Launcher bundles (`NativeAOT`) · All-In-One (`Broiler.Office`) |
| **Broiler Browser** | [Releases](https://github.com/Broiler-Platform/Broiler.Browser/releases) | `win-x64` and `linux-x64`, each self-contained single-file or framework-dependent · Android `.apk` / `.aab` |
| **Broiler Mail** | [Source and workflows](https://github.com/Broiler-Platform/Broiler.Mail) | `win-x64` / `win-arm64` *(NativeAOT and framework-dependent)* and Android `.apk` / `.aab`; unsigned validation builds and draft releases |
| **Broiler Writer** | [Releases](https://github.com/Broiler-Platform/Broiler.Writer/releases) | `win-x64` and `linux-x64`, self-contained *(NativeAOT)* or framework-dependent · Android `.apk` / `.aab` · WebAssembly |
| **Broiler Plate** | [Releases](https://github.com/Broiler-Platform/Broiler.Plate/releases) | `win-x64` and `linux-x64`, self-contained *(NativeAOT)* or framework-dependent · WebAssembly |
| **Broiler Cells** | [Releases](https://github.com/Broiler-Platform/Broiler.Cells/releases) | `win-x64` and `linux-x64`, self-contained *(NativeAOT)* or framework-dependent · Android `.apk` / `.aab` · WebAssembly |
| **Broiler Broadplay** | [Source and workflows](https://github.com/Broiler-Platform/Broiler.Broadplay) | `win-x64` self-contained *(NativeAOT)* or framework-dependent; Linux and WebAssembly heads in source |
| **Broiler Code** | [Source and workflows](https://github.com/Broiler-Platform/Broiler.Code) | `win-x64` and `linux-x64` self-contained single-file or framework-dependent |

Then:

- Launch the WebAssembly editions via [broiler-platform.github.io](https://broiler-platform.github.io/) or self-host them through BOSS
- Build on the platform directly — components publish as NuGet preview packages (`Broiler.Layout`, `Broiler.UI.All`, `Broiler.Documents.Rtf`, `Broiler.Data.AdoNet`, etc.)
- Read the source — each application and each component is its own repository; the [Component Map](https://github.com/Broiler-Platform/.github/blob/main/profile/docs/component-map.md) is the index
- Report bugs and compatibility problems on the repository they belong to

> [!NOTE]
> The combined development snapshots are discontinued. The last one was the Final Broiler
> Preview Package of August 2026; everything since then ships per application from that
> application's own repository, or is assembled artifact-first into the **Broiler Platform Suite (Bluebird)** packages.

Feedback and contributions are always appreciated.

---

## Contributing

Contributions of all kinds are welcome — code, documentation, testing, ideas, interoperability reports, or security analysis.

Please read `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md` and `SECURITY.md` before opening a pull request (and `GOVERNANCE.md` in [`Broiler-Platform/Broiler`](https://github.com/Broiler-Platform/Broiler/blob/main/GOVERNANCE.md) for suite governance and .NET Foundation onboarding).

---

## License

Broiler is licensed under the **Apache License 2.0**.
