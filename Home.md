# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CHANGELOG.md](https://github.com/reeper316099/VariantScope/blob/main/CHANGELOG.md)
- [INTERVIEW.md](https://github.com/reeper316099/VariantScope/blob/main/INTERVIEW.md)
- [LICENSE](https://github.com/reeper316099/VariantScope/blob/main/LICENSE)
- [README.md](https://github.com/reeper316099/VariantScope/blob/main/README.md)
- [docs/ARCHITECTURE.md](https://github.com/reeper316099/VariantScope/blob/main/docs/ARCHITECTURE.md)

</details>



VariantScope is an educational gene variant explorer designed to answer whether disease-causing changes cluster in specific protein regions, whether those regions are confidently structured by AlphaFold, and how rare those variants are in the general population ([README.md:1-6](https://github.com/reeper316099/VariantScope/blob/main/README.md#L1-L6), [docs/ARCHITECTURE.md:1-3](https://github.com/reeper316099/VariantScope/blob/main/docs/ARCHITECTURE.md#L1-L3)). 

The codebase is structured to ship from a single source code repository across three distinct deployment targets using a unified codebase architecture ([docs/ARCHITECTURE.md:7-16](https://github.com/reeper316099/VariantScope/blob/main/docs/ARCHITECTURE.md#L7-L16)).

Sources: [README.md:1-6](https://github.com/reeper316099/VariantScope/blob/main/README.md#L1-L6), [docs/ARCHITECTURE.md:1-16](https://github.com/reeper316099/VariantScope/blob/main/docs/ARCHITECTURE.md#L1-L16)

---

## High-Level Architecture and Deployment Targets

VariantScope provides a single modular codebase that compiles and runs in three deployment environments: as a desktop application built with Electron, as a static web application hosted on GitHub Pages, and locally via a development server ([docs/ARCHITECTURE.md:7-16](https://github.com/reeper316099/VariantScope/blob/main/docs/ARCHITECTURE.md#L7-L16)). Regardless of the target, application logic is cleanly partitioned into domain-agnostic data processing ([src/core](https://github.com/reeper316099/VariantScope/blob/main/src/core)), DOM-rendering components ([src/ui](https://github.com/reeper316099/VariantScope/blob/main/src/ui)), stylesheet design systems ([src/styles](https://github.com/reeper316099/VariantScope/blob/main/src/styles)), and desktop integration layers (`electron/`) ([docs/ARCHITECTURE.md:19-42](https://github.com/reeper316099/VariantScope/blob/main/docs/ARCHITECTURE.md#L19-L42)).

Diagram: Deployment Targets to Code Entities

```mermaid
---
title: "Deployment Targets and Core Architecture"
---
graph TD
    Deployment["Deployment Targets"] --> Electron["Desktop App electron/main.js"]
    Deployment --> Web["Web Version GitHub Pages"]
    Deployment --> Dev["Local Dev npm run dev"]
    
    Electron --> Bridge["src/core/http.js getJson()"]
    Web --> Bridge
    Dev --> Bridge
    
    Bridge --> Core["src/core/ Data Pipeline"]
    Core --> UI["src/ui/ Visualization Layer"]
    Core --> ElectronFetch["electron/fetcher.js"]
```

Sources: [docs/ARCHITECTURE.md:7-42](https://github.com/reeper316099/VariantScope/blob/main/docs/ARCHITECTURE.md#L7-L42)

---

## Getting Started

To initialize the project, run local development commands, execute unit and end-to-end test suites, and review configuration parameters (Vite, Vitest, ESLint, Prettier, and Node.js requirements), consult the dedicated child page.

For details, see [Getting Started](1.1-Getting-Started).

Sources: [docs/ARCHITECTURE.md:33-39](https://github.com/reeper316099/VariantScope/blob/main/docs/ARCHITECTURE.md#L33-L39), [README.md:22-27](https://github.com/reeper316099/VariantScope/blob/main/README.md#L22-L27)

---

## Domain Background and Data Sources

VariantScope integrates public bioinformatics databases—specifically UniProt for canonical protein sequences and accessions, AlphaFold DB for pLDDT structural confidence metrics, ClinVar for disease variant classifications, and gnomAD for population allele frequencies and gene-level constraint metrics ([README.md:32-35](https://github.com/reeper316099/VariantScope/blob/main/README.md#L32-L35), [docs/ARCHITECTURE.md:46-56](https://github.com/reeper316099/VariantScope/blob/main/docs/ARCHITECTURE.md#L46-L56)).

For details, see [Domain Background and Data Sources](1.2-Domain-Background-and-Data-Sources).

Sources: [README.md:32-35](https://github.com/reeper316099/VariantScope/blob/main/README.md#L32-L35), [docs/ARCHITECTURE.md:43-56](https://github.com/reeper316099/VariantScope/blob/main/docs/ARCHITECTURE.md#L43-L56)

---
