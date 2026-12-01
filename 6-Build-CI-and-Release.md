# Build, CI and Release

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/ci.yml](https://github.com/reeper316099/VariantScope/blob/main/.github/workflows/ci.yml)
- [scripts/build-desktop-go.mjs](https://github.com/reeper316099/VariantScope/blob/main/scripts/build-desktop-go.mjs)
- [scripts/package-desktop-go.mjs](https://github.com/reeper316099/VariantScope/blob/main/scripts/package-desktop-go.mjs)

</details>



## Purpose and Scope
This page provides a high-level overview of the build tooling, continuous integration (CI) workflows, Go/Wails desktop packaging pipelines, and release management processes for VariantScope. The infrastructure ensures that code changes are automatically validated via linters and test suites [.github/workflows/ci.yml:16-31](https://github.com/reeper316099/VariantScope/blob/main/.github/workflows/ci.yml#L16-L31), cross-compiled into Go desktop installers [.github/workflows/ci.yml:61-136](https://github.com/reeper316099/VariantScope/blob/main/.github/workflows/ci.yml#L61-L136), and packaged for distribution channels.

For deep technical details on specific workflows, packaging scripts, release channels, or documentation, refer to the child pages:
- [CI Workflows](6.1-CI-Workflows)
- [Desktop Build and Packaging Scripts](6.2-Desktop-Build-and-Packaging-Scripts)
- [Release and Store Publishing](6.3-Release-and-Store-Publishing)
- [Documentation, Screenshots and Project Meta](6.4-Documentation-Screenshots-and-Project-Meta)

Sources: [.github/workflows/ci.yml:1-170](https://github.com/reeper316099/VariantScope/blob/main/.github/workflows/ci.yml#L1-L170), [scripts/build-desktop-go.mjs:1-106](https://github.com/reeper316099/VariantScope/blob/main/scripts/build-desktop-go.mjs#L1-L106), [scripts/package-desktop-go.mjs:1-148](https://github.com/reeper316099/VariantScope/blob/main/scripts/package-desktop-go.mjs#L1-L148)

---

## 6.1 CI Workflows
The continuous integration pipeline is defined in GitHub Actions workflows [.github/workflows/ci.yml:1-171](https://github.com/reeper316099/VariantScope/blob/main/.github/workflows/ci.yml#L1-L171). The main CI workflow (`ci.yml`) executes four primary job groupings on pull requests and pushes to the `main` branch: fast validation checks (`check`), distributed browser end-to-end tests (`e2e-web`), multi-platform Go desktop builds and self-tests (`desktop-go`), and desktop E2E testing driven through WebView2 (`desktop-e2e`) [.github/workflows/ci.yml:15-170](https://github.com/reeper316099/VariantScope/blob/main/.github/workflows/ci.yml#L15-L170).

```mermaid
graph TD
  Trigger["Push or Pull Request"] --> CheckJob["ci.yml: check"]
  Trigger --> WebE2E["ci.yml: e2e-web"]
  Trigger --> DesktopGo["ci.yml: desktop-go"]
  Trigger --> DesktopE2E["ci.yml: desktop-e2e"]

  CheckJob --> Lint["npm run lint"]
  CheckJob --> Unit["vitest run --coverage"]
  CheckJob --> WebBuild["npm run build:web"]

  WebE2E --> Shards["playwright test --shard=1..4"]
  DesktopGo --> BuildScript["node scripts/build-desktop-go.mjs"]
  DesktopGo --> PackageScript["node scripts/package-desktop-go.mjs"]
  DesktopE2E --> PlaywrightDesktop["playwright test --project=desktop"]

  subgraph "Code Entity Space"
    CheckJob
    WebE2E
    DesktopGo
    DesktopE2E
  end
```
*Figure 1: CI Pipeline architecture mapping workflow triggers and job identifiers to execution steps.*

Sources: [.github/workflows/ci.yml:1-170](https://github.com/reeper316099/VariantScope/blob/main/.github/workflows/ci.yml#L1-L170)

For details, see [CI Workflows](6.1-CI-Workflows).

---

## 6.2 Desktop Build and Packaging Scripts
Desktop application compilation and packaging are handled by Node scripts ([scripts/build-desktop-go.mjs](https://github.com/reeper316099/VariantScope/blob/main/scripts/build-desktop-go.mjs) and [scripts/package-desktop-go.mjs](https://github.com/reeper316099/VariantScope/blob/main/scripts/package-desktop-go.mjs)) interacting with the Wails CLI and platform-specific packaging tools [scripts/build-desktop-go.mjs:1-106](https://github.com/reeper316099/VariantScope/blob/main/scripts/build-desktop-go.mjs#L1-L106), [scripts/package-desktop-go.mjs:1-148](https://github.com/reeper316099/VariantScope/blob/main/scripts/package-desktop-go.mjs#L1-L148). Versioning is synchronized between [package.json](https://github.com/reeper316099/VariantScope/blob/main/package.json) and [desktop/wails.json](https://github.com/reeper316099/VariantScope/blob/main/desktop/wails.json) [scripts/build-desktop-go.mjs:24-30](https://github.com/reeper316099/VariantScope/blob/main/scripts/build-desktop-go.mjs#L24-L30). Wails builds the application binary using production flags and embedded Vite assets [scripts/build-desktop-go.mjs:36-50](https://github.com/reeper316099/VariantScope/blob/main/scripts/build-desktop-go.mjs#L36-L50). Packaging scripts generate platform-specific distribution formats including `.dmg` for macOS, NSIS installers and portable executables for Windows, and `.deb`/`.tar.gz` packages for Linux [scripts/package-desktop-go.mjs:3-9](https://github.com/reeper316099/VariantScope/blob/main/scripts/package-desktop-go.mjs#L3-L9).

```mermaid
graph TD
  Pkg["package.json version"] --> Sync["build-desktop-go.mjs version sync"]
  Sync --> WailsBuild["wails build"]
  WailsBuild --> Binaries["desktop/build/bin/"]

  Binaries --> MacPkg["packageMac: hdiutil (.dmg)"]
  Binaries --> WinPkg["packageWindows: NSIS installer and portable"]
  Binaries --> StorePkg["packageStore: MakeAppx (.msix)"]
  Binaries --> LinPkg["packageLinux: dpkg-deb (.deb and .tar.gz)"]

  subgraph "Code Entity Space"
    Sync
    WailsBuild
    MacPkg
    WinPkg
    StorePkg
    LinPkg
  end
```
*Figure 2: Desktop build and packaging script flow transforming source assets into release artifacts.*

Sources: [scripts/build-desktop-go.mjs:1-106](https://github.com/reeper316099/VariantScope/blob/main/scripts/build-desktop-go.mjs#L1-L106), [scripts/package-desktop-go.mjs:1-148](https://github.com/reeper316099/VariantScope/blob/main/scripts/package-desktop-go.mjs#L1-L148)

For details, see [Desktop Build and Packaging Scripts](6.2-Desktop-Build-and-Packaging-Scripts).

---

## 6.3 Release and Store Publishing
Release management is governed by automated GitHub Actions workflows and documentation outlining publication procedures. Release pipelines handle drafting, multi-platform artifact generation, cryptographic checksum generation (`SHA256SUMS.txt`), and publishing release assets. Additionally, Microsoft Store MSIX packaging scripts prepare packages for store submission channels [scripts/package-desktop-go.mjs:122-148](https://github.com/reeper316099/VariantScope/blob/main/scripts/package-desktop-go.mjs#L122-L148).

Sources: [scripts/package-desktop-go.mjs:122-148](https://github.com/reeper316099/VariantScope/blob/main/scripts/package-desktop-go.mjs#L122-L148)

For details, see [Release and Store Publishing](6.3-Release-and-Store-Publishing).

---

## 6.4 Documentation, Screenshots and Project Meta
Project documentation, publishing guides, changelogs, and metadata assets are maintained within the repository to support developer onboarding, release execution, and project governance.

Sources: [scripts/package-desktop-go.mjs:1-10](https://github.com/reeper316099/VariantScope/blob/main/scripts/package-desktop-go.mjs#L1-L10)

For details, see [Documentation, Screenshots and Project Meta](6.4-Documentation-Screenshots-and-Project-Meta).

---
