# Status and Roadmap

[← Back to Broiler Platform](https://github.com/Broiler-Platform)

Broiler is under active development and is **not yet intended for production use**. This summary was reconciled with the aggregate checkout on **10 December 2026**; implementation, test evidence and release acceptance are separate claims.

## Platform snapshot

| Area | Current repository evidence |
|---|---|
| Repository composition | 33 `Broiler.*` component submodules (plus the `broiler-platform.github.io` submodule, and in-tree `Broiler.Launcher` and `Broiler.Office.Server`); 128 declared cross-component product dependency edges |
| Applications | Browser, Mail, Writer, Plate, Cells, Broadplay, Code; Fond under development |
| Application targets | Windows, Linux, Android, and WebAssembly across the platform (see head matrix in [Architecture](architecture.md)) |
| Mail targets | Windows and Android; standalone Linux GUI is deferred to Preview 1 (Mail is included in the All-In-One Linux host) |
| Broiler Platform Suite (Bluebird) | Rebranded from "Broiler Office" to **Broiler Platform Suite** (`Broiler.Launcher`). Codename **Bluebird**: **Preview 0** (unpromoted, .NET Foundation application readiness) covers `Browser`, `Mail` *(Windows)*, `Writer`, `Plate`, and `Cells` in both **Offline** and **Online** NativeAOT Launcher packages; **Preview 1** targets a faster JS engine and production signing. `Broiler.Fond` and `Broiler.Code` are explicitly excluded |
| Self-hosting | BOSS serves WebAssembly Launcher (`/`), Writer (`/writer/`), Cell (`/cell/`), and Plate (`/plate/`) through ASP.NET Core |
| Document codecs | `Broiler.Documents` (format-independent core), `Broiler.Documents.Codecs` (RTF, DOC, DOCX, ODT, HTML, Markdown, CSV, TSV, XLSX, XLS, ODS), and `Broiler.Documents.Codecs.Pdf` (PDF import/export) |
| NativeAOT | Writer, Plate, Cells, Broadplay (`win-x64`), Launcher/All-In-One (`Broiler.Office`), and Mail (`win-x64`/`win-arm64` validation builds) use NativeAOT; Browser (`Broiler.JS` reflection) and Code (Roslyn) remain JIT single-file / framework-dependent |
| Broiler.VM | Core and JavaScript/WebAssembly profiles implemented in part; VM-0 through VM-7 in progress and unaccepted |
| Governance & Foundation readiness | Aggregate root carries `LICENSE`, `THIRD_PARTY_NOTICES.md`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md`, `GOVERNANCE.md`, CycloneDX 1.6 `SBOM.cdx.json`, and [`.NET Foundation` application dossier](https://github.com/Broiler-Platform/Broiler/blob/main/docs/dotnet-foundation-application.md) |

## Standards and visual evidence

Test262, WPT, WPT reftests, public-site render comparisons and privacy-page probes are separate validation surfaces. This documentation update did not run them. Earlier figures (>99.99% Test262; 93%/85% Chromium agreement; 84% pixel-identical reftests) lack a revision-linked report here and are not presented as current measurements.

The aggregate [roadmap](https://github.com/Broiler-Platform/Broiler/blob/main/docs/ROADMAP.md) still calls for a reproducible, pinned Chromium/WPT baseline and fresh Acid and real-world rendering evidence. A Chromium comparison is not a WPT pass rate; matching a reference image does not establish JavaScript conformance or security. Existing [screenshots](screenshots.md) are illustrative development captures.

## Implemented and in progress

- Shared DOM, CSS, layout, HTML rendering, JavaScript, graphics, input, media, document, UI, and data components exist, with component-owned validation suites.
- **Broiler Platform Suite (Bluebird)** unifies Browser, Mail, Writer, Plate, and Cells behind `Broiler.Launcher` with Offline and Online packaging workflows, `suite-release.json` / `suite.lock.json` manifests, SHA-256 verification, and GitHub build provenance attestations; Preview 0 binaries remain unsigned and experimental `Broiler.Fond` / `Broiler.Code` are excluded.
- **Cells** has expanded into a cross-platform spreadsheet across Windows, Linux, Android, and WebAssembly: multi-sheet workbooks (up to 100 × 100 per sheet), formulas (`SUM`, `AVERAGE`, `IF`), cell appearance/borders dialog, sorting and AutoFilter, and XLSX/ODS/XLS/CSV/TSV/Markdown/HTML/PDF support.
- **Plate** now spans Windows, Linux, and WebAssembly with document reading (RTF, DOCX, HTML, Markdown, PDF), image viewing, and folder thumbnail gallery browsing.
- **Writer** spans Windows, Linux, Android, and WebAssembly, adding legacy DOC (`.doc`) open/save support alongside RTF, DOCX, ODT, HTML, Markdown, and PDF opening (Windows/Linux).
- **Broadplay** is an audio and video player separated from Plate's document workflows, with Media Foundation playback on Windows and media inspection on Linux and WebAssembly.
- **Code** includes workspace and C# language-service projects (Roslyn) and content-based per-file human-review and code-assurance tooling (`Hairs`).
- **Mail** includes durable local offline storage backed by `Broiler.Data`, IMAP/SMTP reading and composition, and in-process HTML preview. Provider acceptance and renderer process isolation remain release gates; generated packages are unsigned validation builds.
- **Documents & UI modularization:** Format-dependent codecs (`Broiler.Documents.Codecs`) and PDF codecs (`Broiler.Documents.Codecs.Pdf`) are extracted from format-independent `Broiler.Documents`; extended controls (`Broiler.UI.Extended`) and shell dialogs (`Broiler.UI.Shell`) are extracted from `Broiler.UI`.
- **Broiler.Data** provides an in-memory and persistent file-backed KV store, typed tables, secondary indexes, query engine, SQL parser/engine, and minimal ADO.NET provider.
- **Printing** work includes pagination and PDF spool primitives; the aggregate printing roadmap retains platform and application delivery gates.
- **Fond** milestone 1 is in progress, including an in-memory kernel, encrypted `BFPE` profile storage, bounded FinTS parsing, and a cross-platform `Broiler.UI` desktop host. Live bank qualification and human release sign-off remain pending.
- **VM** includes JavaScript and WebAssembly profiles, bytecode execution and native artifact backends. x86-64 execution exists; ARM64 is emitting-only. No accepted VM milestone or advertised support follows from those implementations.

## Remaining priorities

Current component and aggregate roadmaps track Bluebird Preview 0 publication and .NET Foundation submission, Preview 1 JavaScript engine performance (`Broiler.JS` modernization and `Broiler.VM` JSEAL attachment), reproducible standards evidence, production code signing, renderer isolation, printing, Android and hardware validation, accessibility, and human security review. NuGet package metadata and cross-update/publish workflows exist; release readiness must be checked against the exact component revision and its review record.

Use the [aggregate documentation index](https://github.com/Broiler-Platform/Broiler/blob/main/docs/README.md) to find component-owned plans, including the [Broiler Platform Suite Bluebird roadmap](https://github.com/Broiler-Platform/Broiler/blob/main/docs/broiler-platform-suite-roadmap.md) and [Preview 0 security boundaries](https://github.com/Broiler-Platform/Broiler/blob/main/docs/bluebird-preview-0-security-boundaries.md). For VM acceptance, use its [authoritative status ledger](https://github.com/Broiler-Platform/Broiler.VM/blob/main/docs/roadmap.status.md), rather than inferring completion from a project or API being present.

## Source records

This summary follows component-owned and aggregate records: [Bluebird roadmap](https://github.com/Broiler-Platform/Broiler/blob/main/docs/broiler-platform-suite-roadmap.md), [Mail overview](https://github.com/Broiler-Platform/Broiler.Mail/blob/main/README.md), [Plate overview](https://github.com/Broiler-Platform/Broiler.Plate/blob/main/README.md), [Cells overview](https://github.com/Broiler-Platform/Broiler.Cells/blob/main/README.md), [Broadplay overview](https://github.com/Broiler-Platform/Broiler.Broadplay/blob/main/README.md), [Data overview](https://github.com/Broiler-Platform/Broiler.Data/blob/main/README.md), [Documents Codecs](https://github.com/Broiler-Platform/Broiler.Documents.Codecs/blob/main/README.md), [Fond milestone status](https://github.com/Broiler-Platform/Broiler.Fond/blob/main/README.md), and [VM status](https://github.com/Broiler-Platform/Broiler.VM/blob/main/docs/roadmap.status.md). The [graph snapshot](component-map.json) pins the checked component commits; linked main-branch pages can move after this snapshot.
