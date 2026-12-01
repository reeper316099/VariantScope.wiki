# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CHANGELOG.md](https://github.com/reeper316099/VariantScope/blob/main/CHANGELOG.md)
- [README.md](https://github.com/reeper316099/VariantScope/blob/main/README.md)
- [docs/ARCHITECTURE.md](https://github.com/reeper316099/VariantScope/blob/main/docs/ARCHITECTURE.md)
- [package-lock.json](https://github.com/reeper316099/VariantScope/blob/main/package-lock.json)
- [package.json](https://github.com/reeper316099/VariantScope/blob/main/package.json)

</details>



VariantScope is an educational gene variant explorer designed to answer whether disease-causing changes cluster in specific protein regions, whether those regions are confidently structured by AlphaFold, and how rare those variants are in the general population [README.md:1-6](https://github.com/reeper316099/VariantScope/blob/main/README.md#L1-L6) [docs/ARCHITECTURE.md:1-3](https://github.com/reeper316099/VariantScope/blob/main/docs/ARCHITECTURE.md#L1-L3). 

The codebase is structured to ship from a single source code repository across three distinct deployment targets using a unified architecture [docs/ARCHITECTURE.md:7-16](https://github.com/reeper316099/VariantScope/blob/main/docs/ARCHITECTURE.md#L7-L16).

Sources: [README.md:1-6](https://github.com/reeper316099/VariantScope/blob/main/README.md#L1-L6), [docs/ARCHITECTURE.md:1-16](https://github.com/reeper316099/VariantScope/blob/main/docs/ARCHITECTURE.md#L1-L16)

---

## Deployment Targets and High-Level Architecture

VariantScope provides a single modular codebase that compiles and runs in three deployment environments: as a desktop application built with Go and Wails, as a static web application hosted on GitHub Pages, and locally via a Vite development server [docs/ARCHITECTURE.md:7-16](https://github.com/reeper316099/VariantScope/blob/main/docs/ARCHITECTURE.md#L7-L16) [package.json:18-29](https://github.com/reeper316099/VariantScope/blob/main/package.json#L18-L29). Regardless of the target, application logic is cleanly partitioned into domain-agnostic data processing ([src/core](https://github.com/reeper316099/VariantScope/blob/main/src/core)), DOM-rendering components ([src/ui](https://github.com/reeper316099/VariantScope/blob/main/src/ui)), stylesheet design systems ([src/styles](https://github.com/reeper316099/VariantScope/blob/main/src/styles)), desktop integration layers (`desktop/`), and shared configuration (`config/`) [docs/ARCHITECTURE.md:17-44](https://github.com/reeper316099/VariantScope/blob/main/docs/ARCHITECTURE.md#L17-L44).

Diagram: Deployment Targets and Core Architecture

```mermaid
---
title: "Deployment Targets and Core Architecture"
---
graph TD
    Deployment["Deployment Targets"] --> Desktop["Desktop App desktop/main.go"]
    Deployment --> Web["Web Version GitHub Pages"]
    Deployment --> Dev["Local Dev npm run dev"]
    
    Desktop --> Bridge["src/core/http.js getJson()"]
    Web --> Bridge
    Dev --> Bridge
    
    Bridge --> Core["src/core/ Data Pipeline"]
    Core --> UI["src/ui/ Visualization Layer"]
    Core --> DesktopFetch["desktop/fetcher.go"]
```

Sources: [docs/ARCHITECTURE.md:7-44](https://github.com/reeper316099/VariantScope/blob/main/docs/ARCHITECTURE.md#L7-L44), [package.json:18-29](https://github.com/reeper316099/VariantScope/blob/main/package.json#L18-L29)

---

## Getting Started

To initialize the project, run local development commands, execute unit and end-to-end test suites, and review configuration parameters (Vite, Vitest, ESLint, Prettier, Node.js requirements, and Go/Wails toolchain prerequisites), consult the dedicated child page.

For details, see [Getting Started](1.1-Getting-Started).

Sources: [docs/ARCHITECTURE.md:33-41](https://github.com/reeper316099/VariantScope/blob/main/docs/ARCHITECTURE.md#L33-L41), [README.md:22-28](https://github.com/reeper316099/VariantScope/blob/main/README.md#L22-L28), [package.json:15-41](https://github.com/reeper316099/VariantScope/blob/main/package.json#L15-L41)

---

## Domain Background and Data Sources

VariantScope integrates public bioinformatics databases—specifically UniProt for canonical protein sequences and accessions, AlphaFold DB for pLDDT structural confidence metrics, ClinVar for disease variant classifications, and gnomAD for population allele frequencies and gene-level constraint metrics [README.md:32-35](https://github.com/reeper316099/VariantScope/blob/main/README.md#L32-L35) [docs/ARCHITECTURE.md:46-62](https://github.com/reeper316099/VariantScope/blob/main/docs/ARCHITECTURE.md#L46-L62).

For details, see [Domain Background and Data Sources](1.2-Domain-Background-and-Data-Sources).

Sources: [README.md:32-35](https://github.com/reeper316099/VariantScope/blob/main/README.md#L32-L35), [docs/ARCHITECTURE.md:46-62](https://github.com/reeper316099/VariantScope/blob/main/docs/ARCHITECTURE.md#L46-L62)

---

## Electron to Go Port History

VariantScope's desktop shell migrated from Electron to Go and Wails in version `0.7.0`, significantly reducing application size, memory consumption, and dependency overhead while maintaining full behavioral parity [CHANGELOG.md:5-24](https://github.com/reeper316099/VariantScope/blob/main/CHANGELOG.md#L5-L24).

For details, see [Electron to Go Port History](1.3-Electron-to-Go-Port-History).

Sources: [CHANGELOG.md:5-24](https://github.com/reeper316099/VariantScope/blob/main/CHANGELOG.md#L5-L24), [docs/ARCHITECTURE.md:26-36](https://github.com/reeper316099/VariantScope/blob/main/docs/ARCHITECTURE.md#L26-L36)

---

## Child Pages

- [Getting Started](1.1-Getting-Started) — Install, npm scripts (`dev`, `build:web`, `build:desktop`, `build:app`, `package:app`), Go/Wails toolchain prerequisites, Vite/vitest/eslint/prettier config, Node version, CONTRIBUTING.
- [Domain Background and Data Sources](1.2-Domain-Background-and-Data-Sources) — Biology primer: UniProt accessions, AlphaFold/pLDDT, ClinVar classifications, gnomAD frequencies and constraint metrics.
- [Electron to Go Port History](1.3-Electron-to-Go-Port-History) — Why and how the desktop shell migrated from Electron to Go/Wails: [docs/go-port](https://github.com/reeper316099/VariantScope/blob/main/docs/go-port) phase notes, benchmarking scripts, behavioural parity, and changes for users.

Sources: [CHANGELOG.md:5-24](https://github.com/reeper316099/VariantScope/blob/main/CHANGELOG.md#L5-L24), [docs/ARCHITECTURE.md:1-44](https://github.com/reeper316099/VariantScope/blob/main/docs/ARCHITECTURE.md#L1-L44)

---
