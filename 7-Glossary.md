# Glossary

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CHANGELOG.md](https://github.com/reeper316099/VariantScope/blob/main/CHANGELOG.md)
- [README.md](https://github.com/reeper316099/VariantScope/blob/main/README.md)
- [desktop/go.sum](https://github.com/reeper316099/VariantScope/blob/main/desktop/go.sum)
- [desktop/third_party/PATCHES.md](https://github.com/reeper316099/VariantScope/blob/main/desktop/third_party/PATCHES.md)
- [desktop/third_party/go-webview2/pkg/edge/ICoreWebView2NavigationCompletedEventArgs.go](https://github.com/reeper316099/VariantScope/blob/main/desktop/third_party/go-webview2/pkg/edge/ICoreWebView2NavigationCompletedEventArgs.go)
- [docs/ARCHITECTURE.md](https://github.com/reeper316099/VariantScope/blob/main/docs/ARCHITECTURE.md)

</details>



## Purpose and Scope
This section provides precise definitions of domain-specific concepts (biology and genomics) and codebase architecture terms used throughout VariantScope. Each entry includes its functional role, mathematical or logical definition where applicable, and direct file pointers to the implementation code or documentation.

---

## Domain Terms

### pLDDT
* **Definition:** Predicted Local Distance Difference Test. A per-residue confidence score assigned by AlphaFold ranging from 0 to 100 stored in the B-factor column of PDB files. 
* **Codebase Role:** Used to colorize the 3D molecular viewer and evaluate structural confidence bands (`PLDDT_CONFIDENT >= 70`).
* **Implementation:** [src/core/stats.js:11-12](https://github.com/reeper316099/VariantScope/blob/main/src/core/stats.js#L11-L12), [src/ui/viewer3d.js](https://github.com/reeper316099/VariantScope/blob/main/src/ui/viewer3d.js)

Sources: [src/core/stats.js:11-12](https://github.com/reeper316099/VariantScope/blob/main/src/core/stats.js#L11-L12), [README.md:32](https://github.com/reeper316099/VariantScope/blob/main/README.md#L32)

### VUS
* **Definition:** Variant of Uncertain Significance. A genetic variant whose clinical impact cannot yet be definitively determined based on current medical and scientific evidence.
* **Codebase Role:** Represented in variant tallies, filtered in tables, and styled distinctly (gray spheres) in the 3D structure and lollipop plot.
* **Implementation:** [CHANGELOG.md:44](https://github.com/reeper316099/VariantScope/blob/main/CHANGELOG.md#L44), [src/core/stats.js](https://github.com/reeper316099/VariantScope/blob/main/src/core/stats.js)

Sources: [CHANGELOG.md:44](https://github.com/reeper316099/VariantScope/blob/main/CHANGELOG.md#L44), [README.md:34](https://github.com/reeper316099/VariantScope/blob/main/README.md#L34)

### LOEUF
* **Definition:** Loss-of-Function Observed/Expected Upper Bound Fraction. A gnomAD gene constraint metric representing the upper bound of the confidence interval for the ratio of observed to expected loss-of-function variants. Lower values indicate strong intolerance to variation.
* **Codebase Role:** Displayed as a gene-level constraint score alongside pLI and missense Z scores.
* **Implementation:** [CHANGELOG.md:45](https://github.com/reeper316099/VariantScope/blob/main/CHANGELOG.md#L45), [src/core/gnomad.js](https://github.com/reeper316099/VariantScope/blob/main/src/core/gnomad.js)

Sources: [CHANGELOG.md:45](https://github.com/reeper316099/VariantScope/blob/main/CHANGELOG.md#L45), [README.md:5](https://github.com/reeper316099/VariantScope/blob/main/README.md#L5)

### matchedBy
* **Definition:** An attribute indicating the join strategy used to link a ClinVar clinical record with a gnomAD population frequency record. 
* **Codebase Role:** Distinguishes between genomic coordinate matching (`'coordinates'`), protein-change fallback matching (`'protein'`), or failed matching (`'none'`), preventing ambiguous allele frequency attribution.
* **Implementation:** [src/core/join.js:1-50](https://github.com/reeper316099/VariantScope/blob/main/src/core/join.js#L1-L50), [README.md:46](https://github.com/reeper316099/VariantScope/blob/main/README.md#L46)

Sources: [src/core/join.js:1-50](https://github.com/reeper316099/VariantScope/blob/main/src/core/join.js#L1-L50), [README.md:46](https://github.com/reeper316099/VariantScope/blob/main/README.md#L46)

### Rarity Buckets
* **Definition:** Categorization thresholds applied to allele frequencies (AF) derived from gnomAD population data.
* **Codebase Role:** Classifies variants into discrete bins: `'absent'`, `'ultra-rare'` (`< 1e-5`), `'rare'` (`< 1e-4`), `'low-frequency'` (`< 1e-2`), `'common'`, or `'unknown'`.
* **Implementation:** [src/core/stats.js:3-34](https://github.com/reeper316099/VariantScope/blob/main/src/core/stats.js#L3-L34)

Sources: [src/core/stats.js:3-34](https://github.com/reeper316099/VariantScope/blob/main/src/core/stats.js#L3-L34), [CHANGELOG.md:45](https://github.com/reeper316099/VariantScope/blob/main/CHANGELOG.md#L45)

---

## Codebase and Architecture Terms

### Panels
* **Definition:** Modular UI container components rendering distinct analytical views of gene data (e.g., 3D Viewer, Lollipop Plot, Variant Table, Summary Cards, and Plain Language Explanations).
* **Codebase Role:** Orchestrated by main application logic to synchronize state selections across views.
* **Implementation:** [CHANGELOG.md:41-42](https://github.com/reeper316099/VariantScope/blob/main/CHANGELOG.md#L41-L42), [src/ui/cards.js](https://github.com/reeper316099/VariantScope/blob/main/src/ui/cards.js), [src/ui/table.js](https://github.com/reeper316099/VariantScope/blob/main/src/ui/table.js)

Sources: [CHANGELOG.md:41-42](https://github.com/reeper316099/VariantScope/blob/main/CHANGELOG.md#L41-L42), [src/ui/cards.js](https://github.com/reeper316099/VariantScope/blob/main/src/ui/cards.js)

### Banners
* **Definition:** Top-level notification strips providing transient or persistent status alerts, such as offline status (`"Offline: showing cached data"`) or data expiration (`"Out of date"`).
* **Codebase Role:** Rendered dynamically based on network state and data timestamp checks.
* **Implementation:** [CHANGELOG.md:30-31](https://github.com/reeper316099/VariantScope/blob/main/CHANGELOG.md#L30-L31), [src/main.js](https://github.com/reeper316099/VariantScope/blob/main/src/main.js)

Sources: [CHANGELOG.md:30-31](https://github.com/reeper316099/VariantScope/blob/main/CHANGELOG.md#L30-L31), [src/main.js](https://github.com/reeper316099/VariantScope/blob/main/src/main.js)

### preferences.json
* **Definition:** The structured JSON file stored in the desktop app's data folder that records the user's saved-genes library (`vs:library`), folder hierarchy (`vs:folders`), theme, and recent searches.
* **Codebase Role:** Persists user state across application sessions in the Go desktop app.
* **Implementation:** [desktop/preferences.go](https://github.com/reeper316099/VariantScope/blob/main/desktop/preferences.go), [CHANGELOG.md:26-30](https://github.com/reeper316099/VariantScope/blob/main/CHANGELOG.md#L26-L30)

Sources: [desktop/preferences.go](https://github.com/reeper316099/VariantScope/blob/main/desktop/preferences.go), [CHANGELOG.md:26-30](https://github.com/reeper316099/VariantScope/blob/main/CHANGELOG.md#L26-L30)

### api-cache
* **Definition:** The local persistence directory containing raw JSON responses retrieved from public APIs (`UniProt`, `AlphaFold`, `ClinVar`, `gnomAD`).
* **Codebase Role:** Enables offline operation in the desktop app and fast loading times without redundant network requests.
* **Navigation/Storage:** Stored as files in the app data folder (`api-cache/<GENE>~<hash>.json`) on desktop or `localStorage` on the web.
* **Implementation:** [README.md:52](https://github.com/reeper316099/VariantScope/blob/main/README.md#L52), [desktop/cache.go](https://github.com/reeper316099/VariantScope/blob/main/desktop/cache.go)

Sources: [README.md:52](https://github.com/reeper316099/VariantScope/blob/main/README.md#L52), [desktop/cache.go](https://github.com/reeper316099/VariantScope/blob/main/desktop/cache.go)

### Wails Bridge
* **Definition:** The secure Inter-Process Communication (IPC) boundary exposed to the web view via `window.api`, interfacing the frontend with the Go backend.
* **Codebase Role:** Exposes exactly six functions (`fetchJson`, `saveFile`, `loadCache`, `listCache`, `deleteCache`, `getAppVersion`) to sandbox the renderer.
* **Implementation:** [desktop/bridge/wails-bridge.js](https://github.com/reeper316099/VariantScope/blob/main/desktop/bridge/wails-bridge.js), [desktop/app.go](https://github.com/reeper316099/VariantScope/blob/main/desktop/app.go)

Sources: [desktop/bridge/wails-bridge.js](https://github.com/reeper316099/VariantScope/blob/main/desktop/bridge/wails-bridge.js), [desktop/app.go](https://github.com/reeper316099/VariantScope/blob/main/desktop/app.go)

### WebView2
* **Definition:** Microsoft's embeddable web control based on Chromium used by Wails to render the UI on Windows systems.
* **Codebase Role:** Provides the host web runtime for the Go desktop application on Windows, requiring patched COM vtables for event interception.
* **Implementation:** [CHANGELOG.md:16](https://github.com/reeper316099/VariantScope/blob/main/CHANGELOG.md#L16), [desktop/third_party/PATCHES.md](https://github.com/reeper316099/VariantScope/blob/main/desktop/third_party/PATCHES.md)

Sources: [CHANGELOG.md:16](https://github.com/reeper316099/VariantScope/blob/main/CHANGELOG.md#L16), [desktop/third_party/PATCHES.md](https://github.com/reeper316099/VariantScope/blob/main/desktop/third_party/PATCHES.md)

### NSIS
* **Definition:** Nullsoft Scriptable Install System. An open-source scripting tool used to build Windows desktop installer executables.
* **Codebase Role:** Used to package the compiled Go binary and assets into a Windows installer `.exe`.
* **Implementation:** [scripts/build-desktop-go.mjs](https://github.com/reeper316099/VariantScope/blob/main/scripts/build-desktop-go.mjs), [docs/PUBLISHING.md](https://github.com/reeper316099/VariantScope/blob/main/docs/PUBLISHING.md)

Sources: [scripts/build-desktop-go.mjs](https://github.com/reeper316099/VariantScope/blob/main/scripts/build-desktop-go.mjs), [docs/PUBLISHING.md](https://github.com/reeper316099/VariantScope/blob/main/docs/PUBLISHING.md)

### MSIX
* **Definition:** A Windows app package format that provides a modern packaging and deployment experience for Windows applications.
* **Codebase Role:** Packages the desktop application for submission to the Microsoft Store via Partner Center.
* **Implementation:** [CHANGELOG.md:18](https://github.com/reeper316099/VariantScope/blob/main/CHANGELOG.md#L18), [docs/MICROSOFT_STORE.md](https://github.com/reeper316099/VariantScope/blob/main/docs/MICROSOFT_STORE.md)

Sources: [CHANGELOG.md:18](https://github.com/reeper316099/VariantScope/blob/main/CHANGELOG.md#L18), [docs/MICROSOFT_STORE.md](https://github.com/reeper316099/VariantScope/blob/main/docs/MICROSOFT_STORE.md)

### Shard
* **Definition:** A parallel execution partition within GitHub Actions CI workflows.
* **Codebase Role:** Splits end-to-end web test suites across concurrent runner jobs to minimize pipeline duration.
* **Implementation:** [README.md:61](https://github.com/reeper316099/VariantScope/blob/main/README.md#L61), [.github/workflows/ci.yml](https://github.com/reeper316099/VariantScope/blob/main/.github/workflows/ci.yml)

Sources: [README.md:61](https://github.com/reeper316099/VariantScope/blob/main/README.md#L61), [.github/workflows/ci.yml](https://github.com/reeper316099/VariantScope/blob/main/.github/workflows/ci.yml)

### Dry Run
* **Definition:** A verification or test execution phase that simulates actions (such as packaging builds or publishing releases) without committing persistent changes or pushing external artifacts.
* **Codebase Role:** Used in release pipelines and validation scripts to catch configuration or syntax errors early.
* **Implementation:** [.github/workflows/release.yml](https://github.com/reeper316099/VariantScope/blob/main/.github/workflows/release.yml), [package.json](https://github.com/reeper316099/VariantScope/blob/main/package.json)

Sources: [.github/workflows/release.yml](https://github.com/reeper316099/VariantScope/blob/main/.github/workflows/release.yml), [package.json](https://github.com/reeper316099/VariantScope/blob/main/package.json)

### Self-Test
* **Definition:** An automated diagnostic suite embedded in the Go desktop application and test scripts to verify internal navigation and data parsing pipelines.
* **Codebase Role:** Executes end-to-end sanity checks across platforms during CI and development.
* **Implementation:** [desktop/selftest.go](https://github.com/reeper316099/VariantScope/blob/main/desktop/selftest.go), [scripts/selftest-desktop-go.mjs](https://github.com/reeper316099/VariantScope/blob/main/scripts/selftest-desktop-go.mjs)

Sources: [desktop/selftest.go](https://github.com/reeper316099/VariantScope/blob/main/desktop/selftest.go), [scripts/selftest-desktop-go.mjs](https://github.com/reeper316099/VariantScope/blob/main/scripts/selftest-desktop-go.mjs)

---

## Domain Space to Code Entity Mapping

Diagram illustrating how abstract genomic and structural domain concepts map directly to underlying core JavaScript modules and functions.

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        A["pLDDT Confidence"]
        B["Variant Rarity Bucket"]
        C["Coordinate vs Protein Join"]
    end

    subgraph "CodeEntitySpace"
        D["src/core/stats.js:PLDDT_CONFIDENT"]
        E["src/core/stats.js:rarityFromAf()"]
        F["src/core/join.js:matchVariants()"]
    end

    A --> D
    B --> E
    C --> F
```
Sources: [src/core/stats.js:3-34](https://github.com/reeper316099/VariantScope/blob/main/src/core/stats.js#L3-L34), [src/core/join.js:1-50](https://github.com/reeper316099/VariantScope/blob/main/src/core/join.js#L1-L50)

---

## System Architecture Space to Code Entity Mapping

Diagram illustrating how architectural concepts (`preferences.json`, `api-cache`, `Wails Bridge`) correspond to implementation files and runtime objects in the codebase.

```mermaid
graph TD
    subgraph "ArchitecturalSpace"
        G["preferences.json Storage"]
        H["api-cache Disk Store"]
        I["Wails Preload Bridge"]
    end

    subgraph "CodeEntitySpace"
        J["desktop/preferences.go"]
        K["desktop/cache.go"]
        L["desktop/bridge/wails-bridge.js"]
    end

    G --> J
    H --> K
    I --> L
```
Sources: [desktop/preferences.go](https://github.com/reeper316099/VariantScope/blob/main/desktop/preferences.go), [desktop/cache.go](https://github.com/reeper316099/VariantScope/blob/main/desktop/cache.go), [desktop/bridge/wails-bridge.js](https://github.com/reeper316099/VariantScope/blob/main/desktop/bridge/wails-bridge.js)
