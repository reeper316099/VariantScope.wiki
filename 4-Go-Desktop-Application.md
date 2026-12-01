# Go Desktop Application

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/reeper316099/VariantScope/blob/main/README.md)
- [desktop/app.go](https://github.com/reeper316099/VariantScope/blob/main/desktop/app.go)
- [desktop/main.go](https://github.com/reeper316099/VariantScope/blob/main/desktop/main.go)
- [docs/ARCHITECTURE.md](https://github.com/reeper316099/VariantScope/blob/main/docs/ARCHITECTURE.md)

</details>



## Purpose and Scope

The **Go Desktop Application** module provides the native desktop execution environment for VariantScope, packaging the shared web renderer inside a Go and Wails desktop wrapper. This architecture allows the application to run as a standalone desktop client on Windows, macOS, and Linux, providing desktop-only features such as a native menu bar ([desktop/main.go:56](https://github.com/reeper316099/VariantScope/blob/main/desktop/main.go#L56)), local HTTPS fetch proxying bypassing browser CORS restrictions ([desktop/app.go:64-66](https://github.com/reeper316099/VariantScope/blob/main/desktop/app.go#L64-L66), [desktop/fetcher.go](https://github.com/reeper316099/VariantScope/blob/main/desktop/fetcher.go)), native file system disk caching ([desktop/app.go:35](https://github.com/reeper316099/VariantScope/blob/main/desktop/app.go#L35), [desktop/cache.go](https://github.com/reeper316099/VariantScope/blob/main/desktop/cache.go)), folder organization ([README.md:54-63](https://github.com/reeper316099/VariantScope/blob/main/README.md#L54-L63)), and a secure Go-to-WebView bridge ([desktop/app.go:64-114](https://github.com/reeper316099/VariantScope/blob/main/desktop/app.go#L64-L114), [desktop/bridge/wails-bridge.js](https://github.com/reeper316099/VariantScope/blob/main/desktop/bridge/wails-bridge.js)).

This page serves as a high-level overview of the Go desktop application layer. For detailed technical specifications, refer to the child pages:
- For window creation, single-instance locks, window state persistence, menus, preferences, and feature flags, see [Main Process, Window and Menus](4.1-Main-Process-Window-and-Menus).
- For allowlists, Content Security Policies, and the six-function Wails bridge surface, see [Security: Allowlist, CSP and the Wails Bridge](4.2-Security-Allowlist-CSP-and-the-Wails-Bridge).
- For HTTPS fetching rules, rate-limiting, and atomic file-backed caching, see [Fetcher and Disk Cache](4.3-Fetcher-and-Disk-Cache).
- For patched third-party Wails and go-webview2 integrations, see [Patched Third-Party Wails and go-webview2](4.4-Patched-Third-Party-Wails-and-go-webview2).
- For self-tests and end-to-end automation hooks, see [Self-Tests and E2E Hooks in Go](4.5-Self-Tests-and-E2E-Hooks-in-Go).

```mermaid
graph TD
  subgraph "NaturalLanguageSpace"
    A["Go Desktop Client"] --> B["Wails Main Window Manager"]
    A --> C["Security and Wails Bridge"]
    A --> D["Disk-Backed Storage & Fetcher"]
  end
  subgraph "CodeEntitySpace"
    B --> E["desktop/main.go"]
    B --> F["desktop/app.go"]
    C --> G["desktop/allowlist.go"]
    C --> H["desktop/bridge/wails-bridge.js"]
    D --> I["desktop/cache.go"]
    D --> J["desktop/fetcher.go"]
  end
```
Sources: [desktop/main.go:1-76](https://github.com/reeper316099/VariantScope/blob/main/desktop/main.go#L1-L76), [desktop/app.go:21-39](https://github.com/reeper316099/VariantScope/blob/main/desktop/app.go#L21-L39), [desktop/fetcher.go:1-20](https://github.com/reeper316099/VariantScope/blob/main/desktop/fetcher.go#L1-L20)

---

## 4.1 Main Process, Window and Menus

The desktop main process controls the application startup, single-instance enforcement, and native window creation. Managed primarily via [desktop/main.go:31-80](https://github.com/reeper316099/VariantScope/blob/main/desktop/main.go#L31-L80), the application initializes user data directories ([desktop/main.go:32-35](https://github.com/reeper316099/VariantScope/blob/main/desktop/main.go#L32-L35)), loads window state persistence ([desktop/main.go:37](https://github.com/reeper316099/VariantScope/blob/main/desktop/main.go#L37) via windowstate.go), and configures Wails application options such as minimum window dimensions and asset servers ([desktop/main.go:42-59](https://github.com/reeper316099/VariantScope/blob/main/desktop/main.go#L42-L59)).

Native window menus, keyboard accelerators, preferences storage ([desktop/app.go:68-73](https://github.com/reeper316099/VariantScope/blob/main/desktop/app.go#L68-L73)), and feature flags are coordinated through bound Go methods on the `App` struct ([desktop/app.go:22-31](https://github.com/reeper316099/VariantScope/blob/main/desktop/app.go#L22-L31)).

For details, see [Main Process, Window and Menus](4.1-Main-Process-Window-and-Menus).

Sources: [desktop/main.go:31-80](https://github.com/reeper316099/VariantScope/blob/main/desktop/main.go#L31-L80), [desktop/app.go:21-79](https://github.com/reeper316099/VariantScope/blob/main/desktop/app.go#L21-L79)

---

## 4.2 Security: Allowlist, CSP and the Wails Bridge

VariantScope enforces a strict security posture for its Go desktop build by combining strict asset server middleware, Content Security Policies, and a validated bridge surface. The Wails bridge ([desktop/bridge/wails-bridge.js](https://github.com/reeper316099/VariantScope/blob/main/desktop/bridge/wails-bridge.js)) exposes a minimal, explicit API surface (`window.api`) containing exactly six functions: `fetchJson`, `saveFile`, `openExternal`, `listCache`, `deleteCache`, and `getAppInfo` ([desktop/app.go:64-114](https://github.com/reeper316099/VariantScope/blob/main/desktop/app.go#L64-L114)).

External URL navigation is restricted via an allowlist ([desktop/allowlist.go](https://github.com/reeper316099/VariantScope/blob/main/desktop/allowlist.go)), ensuring that only trusted genomic data provider domains can be queried. Custom CSP headers are injected via [desktop/main.go:107-121](https://github.com/reeper316099/VariantScope/blob/main/desktop/main.go#L107-L121) and defined in [desktop/main.go:126-130](https://github.com/reeper316099/VariantScope/blob/main/desktop/main.go#L126-L130) to prevent cross-site scripting vulnerabilities.

```mermaid
graph TD
  subgraph "Renderer Process"
    UI["Web UI Window"] -->|window.api.fetchJson| Bridge["desktop/bridge/wails-bridge.js"]
  end
  Bridge -->|wails.go.main.App.FetchJSON| Main["desktop/app.go"]
  Main -->|fetcher.go| Security["desktop/allowlist.go"]
  Security -->|HTTPS Only| External["External APIs"]
```
Sources: [desktop/main.go:107-130](https://github.com/reeper316099/VariantScope/blob/main/desktop/main.go#L107-L130), [desktop/app.go:64-66](https://github.com/reeper316099/VariantScope/blob/main/desktop/app.go#L64-L66), [desktop/fetcher.go:1-30](https://github.com/reeper316099/VariantScope/blob/main/desktop/fetcher.go#L1-L30)

For details, see [Security: Allowlist, CSP and the Wails Bridge](4.2-Security-Allowlist-CSP-and-the-Wails-Bridge).

---

## 4.3 Fetcher and Disk Cache

To ensure high performance and reliable offline operation, the desktop application routes all network requests through a dedicated Go background fetcher ([desktop/fetcher.go](https://github.com/reeper316099/VariantScope/blob/main/desktop/fetcher.go)) and a persistent disk cache ([desktop/cache.go](https://github.com/reeper316099/VariantScope/blob/main/desktop/cache.go)). 

The disk cache stores API responses as individual JSON files within the application's data directory ([desktop/app.go:35](https://github.com/reeper316099/VariantScope/blob/main/desktop/app.go#L35)), utilizing a naming convention keyed by gene tags and hashes. This layout enables fast traversal, size tracking per gene group ([desktop/app.go:76-79](https://github.com/reeper316099/VariantScope/blob/main/desktop/app.go#L76-L79)), and atomic writes using temporary files and renames to prevent corruption during unexpected terminations.

For details, see [Fetcher and Disk Cache](4.3-Fetcher-and-Disk-Cache).

Sources: [desktop/app.go:35-38](https://github.com/reeper316099/VariantScope/blob/main/desktop/app.go#L35-L38), [desktop/fetcher.go:1-40](https://github.com/reeper316099/VariantScope/blob/main/desktop/fetcher.go#L1-L40), [desktop/cache.go:1-50](https://github.com/reeper316099/VariantScope/blob/main/desktop/cache.go#L1-L50)

---

## 4.4 Patched Third-Party Wails and go-webview2

The desktop application integrates modified versions of Wails and `go-webview2` located in [desktop/third_party/PATCHES.md](https://github.com/reeper316099/VariantScope/blob/main/desktop/third_party/PATCHES.md). These patches enforce rigorous navigation blocking, new-window refusal, permission denials, macOS App Nap and background-test accommodations, and Windows COM vtable additions required for robust stability across platforms.

For details, see [Patched Third-Party Wails and go-webview2](4.4-Patched-Third-Party-Wails-and-go-webview2).

Sources: [desktop/main.go:50-52](https://github.com/reeper316099/VariantScope/blob/main/desktop/main.go#L50-L52), [desktop/third_party/PATCHES.md:1-20](https://github.com/reeper316099/VariantScope/blob/main/desktop/third_party/PATCHES.md#L1-L20)

---

## 4.5 Self-Tests and E2E Hooks in Go

To automate quality assurance and regression testing, the Go application includes built-in self-test routines ([desktop/selftest.go](https://github.com/reeper316099/VariantScope/blob/main/desktop/selftest.go)) and automation hooks ([desktop/e2e.go](https://github.com/reeper316099/VariantScope/blob/main/desktop/e2e.go)). These mechanisms interface with external test scripts such as [scripts/selftest-desktop-go.mjs](https://github.com/reeper316099/VariantScope/blob/main/scripts/selftest-desktop-go.mjs) to validate navigation, gene loading, and bridge integrity in both headless and interactive modes.

For details, see [Self-Tests and E2E Hooks in Go](4.5-Self-Tests-and-E2E-Hooks-in-Go).

Sources: [desktop/main.go:55](https://github.com/reeper316099/VariantScope/blob/main/desktop/main.go#L55), [desktop/app.go:45-51](https://github.com/reeper316099/VariantScope/blob/main/desktop/app.go#L45-L51), [desktop/selftest.go:1-30](https://github.com/reeper316099/VariantScope/blob/main/desktop/selftest.go#L1-L30)

---
