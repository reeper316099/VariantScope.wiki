# Testing

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [playwright.config.js](https://github.com/reeper316099/VariantScope/blob/main/playwright.config.js)
- [vitest.config.js](https://github.com/reeper316099/VariantScope/blob/main/vitest.config.js)

</details>



VariantScope employs a multi-layered testing strategy to guarantee stability across its core business logic, web deployment, and Go desktop application. The test suite combines fast, isolated unit tests with comprehensive end-to-end (E2E) workflows that simulate real user interactions, API fetches, and rendering pipelines.

```mermaid
graph TD
    subgraph "Test Runners"
        Vitest[vitest.config.js] --> UnitTests["Unit Tests (tests/unit)"]
        Playwright[playwright.config.js] --> WebE2E["Web E2E Tests (tests/e2e/web.spec.js)"]
        Playwright --> DesktopE2E["Desktop E2E Tests (tests/e2e/desktop.spec.js)"]
    end
    subgraph "Execution & Environment"
        WebE2E --> WebServer["Vite Preview Server (localhost:4180)"]
        WebE2E --> SwiftShader["WebGL SwiftShader (WEBGL_ARGS)"]
        DesktopE2E --> GoApp["Go App via WebView2 Port"]
    end
    
    classDef default stroke:#000,fill:none;
```
*Sources: [vitest.config.js:1-10](https://github.com/reeper316099/VariantScope/blob/main/vitest.config.js#L1-L10), [playwright.config.js:1-52](https://github.com/reeper316099/VariantScope/blob/main/playwright.config.js#L1-L52) *

---

## 5.1 Unit Tests and Fixtures

Unit tests isolate individual modules within the core data pipeline and security layers, running in a lightweight Node environment via Vitest [vitest.config.js:1-10](https://github.com/reeper316099/VariantScope/blob/main/vitest.config.js#L1-L10). Coverage is enforced across core data handlers and critical security allowlists to catch regressions early without requiring live network calls or browser rendering engines.

For details on test suites, mock fixtures, and API response snapshots, see [Unit Tests and Fixtures](5.1-Unit-Tests-and-Fixtures).

*Sources: [vitest.config.js:1-10](https://github.com/reeper316099/VariantScope/blob/main/vitest.config.js#L1-L10) *

---

## 5.2 Web E2E Tests

Web E2E tests validate the production build inside a real browser environment against live public APIs. Because headless CI runners lack physical GPUs, Playwright is configured with software `--use-angle=swiftshader` to ensure 3D protein structures successfully render and color correctly [playwright.config.js:5-11](https://github.com/reeper316099/VariantScope/blob/main/playwright.config.js#L5-L11). Tests exercise core navigation, multi-gene datasets, residue selection, and bidirectional view synchronization [playwright.config.js:24-38](https://github.com/reeper316099/VariantScope/blob/main/playwright.config.js#L24-L38).

For details on Playwright projects, WebGL configuration, test helper utilities, and screenshot verification specs, see [Web E2E Tests](5.2-Web-E2E-Tests).

*Sources: [playwright.config.js:1-52](https://github.com/reeper316099/VariantScope/blob/main/playwright.config.js#L1-L52) *

---

## 5.3 Desktop E2E and Go Tests

Desktop E2E and Go tests target the Go desktop application and backend logic. They verify that the desktop application properly drives the Go app via WebView2 debug ports, while Go unit tests cover modules like allowlists, HTTP fetching, CSP policy, menus, preferences, and window state persistence.

For details on WebView2 test execution, desktop automation hooks, and Go unit test suites, see [Desktop E2E and Go Tests](5.3-Desktop-E2E-and-Go-Tests).

*Sources: [playwright.config.js:39-41](https://github.com/reeper316099/VariantScope/blob/main/playwright.config.js#L39-L41) *

---
