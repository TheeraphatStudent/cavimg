# cavimg Fundamental Project Design

This document is the architectural map for the repository. It describes the
published browser library, the optional MCP adoption server, and the development
systems that verify both.

## System context and repository boundaries

```mermaid
flowchart TB
    Developer["Application developer"]
    Agent["AI coding agent / MCP client"]
    Browser["End user's browser"]

    subgraph Target["Consumer frontend project"]
        App["HTML, Vite, Next.js, Angular, or another frontend"]
        Tag["&lt;cav-img&gt; custom element"]
    end

    subgraph Repo["cavimg repository"]
        subgraph Library["packages/cavimg — published npm package"]
            Entry["index.ts<br/>public API and safe auto-registration"]
            Element["cav-img-element.ts<br/>element lifecycle and orchestration"]
            Loader["loader.ts<br/>CORS image load and ImageBitmap decode"]
            Renderer["render.ts<br/>DPR-aware canvas drawing"]
            Fit["fit.ts<br/>contain / cover / fill geometry"]
            Protection["protect.ts<br/>block drag and context menu"]
            Types["types.ts<br/>shared public types"]

            Entry --> Element
            Entry --> Loader
            Entry --> Renderer
            Element --> Loader
            Element --> Renderer
            Element --> Protection
            Element --> Types
            Renderer --> Fit
            Fit --> Types
        end

        subgraph Adoption["packages/cavimg-mcp — optional Go stdio server"]
            MCPServer["main.go<br/>MCP server and stdio transport"]
            Tools["internal/tools<br/>four typed tool handlers"]
            Confine["internal/workspace<br/>workspace path confinement"]
            Detect["internal/detect<br/>framework and package-manager detection"]
            Scan["internal/scan<br/>find image usages"]
            Rewrite["internal/rewrite + textdiff<br/>idempotent rewrite and diff"]

            MCPServer --> Tools
            Tools --> Confine
            Tools --> Detect
            Tools --> Scan
            Tools --> Rewrite
        end

        Examples["examples/<br/>Vite, Next.js, and Angular integrations"]
        Unit["Unit tests<br/>Vitest + happy-dom and Go tests"]
        E2E["e2e/<br/>Playwright protection and performance checks"]
        Evidence["docs/ and images/<br/>threat model and captured evidence"]

        Examples --> Entry
        Unit --> Element
        Unit --> Tools
        E2E --> Examples
        E2E --> Evidence
    end

    Developer -->|"installs and imports cavimg"| App
    Agent -->|"MCP over stdio"| MCPServer
    Tools -->|"detects, installs, scans, and rewrites"| App
    App --> Tag
    Tag --> Entry
    Browser -->|"runs the frontend"| Tag
```

The npm library is the runtime product. The MCP server is a development-time
assistant that adopts the npm library into another project; it is not involved
when an end user views an image.

## Browser runtime flow

```mermaid
sequenceDiagram
    autonumber
    participant App as Consumer application
    participant Element as CavImgElement
    participant Loader as loadImageBitmap
    participant Web as Browser image loader
    participant Canvas as Shadow-DOM canvas
    participant Observer as ResizeObserver

    App->>Element: Set src property/attribute or call load(url)
    Element->>Element: Retain URL in private #url and start a load token
    Element->>Loader: loadImageBitmap(url)
    Loader->>Web: Load with crossOrigin=anonymous and decoding=async
    Web-->>Loader: Decoded image
    Loader->>Web: createImageBitmap(image)
    Web-->>Loader: ImageBitmap
    Loader-->>Element: Cached bitmap
    Element->>Element: Remove the public src attribute
    Element->>Element: Set the natural aspect ratio
    Element->>Canvas: Size for CSS box × devicePixelRatio
    Element->>Canvas: Compute fit rectangle and draw bitmap
    Element-->>App: Dispatch cav-load
    Observer-->>Element: Element size changed
    Element->>Canvas: Redraw the cached bitmap without refetching

    alt Load or decode fails
        Loader-->>Element: Error without exposing the URL
        Element-->>App: Dispatch cav-error
    end
```

Disconnecting the custom element stops observers and protection listeners, but
keeps `#url` and `#bitmap`. Reconnecting therefore redraws from the decoded bitmap
without another network request. A newer load token supersedes an older in-flight
request so stale results cannot replace the current image.

## MCP adoption flow

```mermaid
flowchart LR
    Client["AI coding agent"]
    Server["cavimg-mcp<br/>stdio server"]
    Guard["Confine project_path to<br/>CAVIMG_WORKSPACE_ROOT"]
    DetectTool["detect_project"]
    InstallTool["install_cavimg<br/>dry-run by default"]
    ListTool["list_image_usages"]
    ApplyTool["apply_cavimg<br/>dry-run by default"]
    Project["Target frontend project"]
    Registry["npm registry"]

    Client -->|"JSON-RPC / MCP"| Server
    Server --> Guard
    Guard --> DetectTool
    Guard --> InstallTool
    Guard --> ListTool
    Guard --> ApplyTool
    DetectTool -->|"read framework, TypeScript, and lockfiles"| Project
    ListTool -->|"scan supported source files"| Project
    InstallTool -->|"run selected package manager when approved"| Registry
    InstallTool -->|"update dependencies"| Project
    ApplyTool -->|"return diff or rewrite img tags"| Project
```

Every MCP tool validates its path before reading or writing. Installation and
rewriting are non-mutating unless the caller explicitly disables dry-run.

## Build and verification loop

```mermaid
flowchart LR
    Source["packages/cavimg/src"]
    Build["tsup build"]
    Dist["dist/<br/>ESM + IIFE + declarations"]
    Examples["Framework examples"]
    UnitTS["Vitest + happy-dom"]
    E2E["Playwright E2E"]
    Artifacts["images/*.png, *.gif, and perf JSON"]
    GoSource["packages/cavimg-mcp"]
    GoTests["go test ./..."]
    Container["Containerized stdio server"]

    Source --> Build --> Dist --> Examples --> E2E --> Artifacts
    Source --> UnitTS
    GoSource --> GoTests
    GoSource --> Container
```

## Architectural invariants

- `cavimg` provides casual copy deterrence, not DRM. Network inspection,
  screenshots, canvas export, and automated scraping remain possible.
- The source URL is removed from the DOM after loading, but it remains in private
  JavaScript state and was necessarily visible to the network layer.
- The shadow root is open for accessibility and testability; the protection comes
  from canvas rendering and removal of normal image affordances.
- Rendering is responsive and DPR-aware. Resize redraws reuse the cached
  `ImageBitmap`.
- `defineCavImg()` is idempotent and safe during server-side rendering because it
  no-ops when `customElements` is unavailable.
- The npm package has zero runtime dependencies and publishes built files only.
- Cross-origin image hosts must permit CORS because loading uses
  `crossOrigin="anonymous"`.
- MCP mutations are path-confined, dry-run-first, and designed to be idempotent.

## Source map

| Concern | Primary source |
|---|---|
| Public npm API and registration | [`packages/cavimg/src/index.ts`](../packages/cavimg/src/index.ts) |
| Custom-element lifecycle | [`packages/cavimg/src/cav-img-element.ts`](../packages/cavimg/src/cav-img-element.ts) |
| Loading and decoding | [`packages/cavimg/src/loader.ts`](../packages/cavimg/src/loader.ts) |
| Canvas rendering and fit math | [`packages/cavimg/src/render.ts`](../packages/cavimg/src/render.ts), [`fit.ts`](../packages/cavimg/src/fit.ts) |
| Browser interaction hardening | [`packages/cavimg/src/protect.ts`](../packages/cavimg/src/protect.ts) |
| MCP entry point and tools | [`packages/cavimg-mcp/main.go`](../packages/cavimg-mcp/main.go), [`internal/tools/tools.go`](../packages/cavimg-mcp/internal/tools/tools.go) |
| Threat-model limits | [`docs/threat-matrix.md`](threat-matrix.md) |
| Cross-framework verification | [`e2e/`](../e2e/) and [`examples/`](../examples/) |
