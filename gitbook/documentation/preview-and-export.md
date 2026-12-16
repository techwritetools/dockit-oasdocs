---
description: Live Scalar API preview, standalone HTML docs, public spec export, format conversion, and code snippets
icon: file-export
---

# Preview & Export

DocKit includes built-in rendering, conversion, and publishing utilities so you can preview documentation locally and produce clean artifacts for external consumers.

---

## Native OpenAPI Preview

Run **DocKit: Open OpenAPI Preview** (`dockit.openPreview`) from the editor title bar or Command Palette to open an interactive, modern API reference panel powered by an offline bundled **Scalar API Reference** engine.

* **VS Code Theme Integration:** Styled automatically with your active VS Code light or dark theme tokens.
* **Bi-Directional Sync:** Selecting an endpoint in the editor or Outline scrolls the preview to that operation, and updates automatically as you edit.
* **Inline Audit Badges:** Surfaces validation and quality warning badges directly alongside operations in the preview.
* **In-Editor "Try It Out" Request Runner:** Click **Try It Out** on any operation bar in the preview to send live HTTP requests through the VS Code extension host (supporting `localhost` and staging URLs, Bearer / API-Key / Basic auth injection, path/query/header parameters, and sample request bodies).

<figure><img src=".gitbook/assets/dockit-preview.gif" alt="DocKit Native OpenAPI Preview in split view"><figcaption>Side-by-side OpenAPI Preview powered by Scalar</figcaption></figure>

* Bi-directional editor synchronization and inline audit warning badges.

---

## Export Standalone HTML Documentation

Run **DocKit: Export OpenAPI Documentation (HTML)** (`dockit.exportPreviewHtml`) from the preview toolbar, editor title bar, or Command Palette to generate a shareable HTML documentation portal for your API:

* **Offline Bundle:** Embeds the Scalar runtime directly into a single self-contained `.html` file that works with zero internet access.
* **Public-Only Offline Bundle:** When internal markers (`x-internal`) are present, optionally strip internal endpoints and unused components to produce a public-facing offline `.html` file.
* **Lightweight CDN Bundle:** Produces a minimal (~50 KB) `.html` file that loads Scalar from jsDelivr CDN.

<figure><img src=".gitbook/assets/dockit-export.gif" alt="DocKit Standalone HTML Export dialog"><figcaption>Exported interactive documentation viewed in a browser</figcaption></figure>

---

## Export Public Specification

When maintaining a single source-of-truth OpenAPI spec that mixes public endpoints with internal/beta operations, right-click in the editor (or use the Command Palette) and run **DocKit: Export Public Spec (Remove Internal Endpoints)** (`dockit.exportPublicSpec`):

1. Mark internal operations, paths, or webhooks with `"x-internal": true` (configurable via `dockit.publicExport.internalExtension`).
2. Run the export command to generate `<filename>.public.json` or `<filename>.public.yaml` alongside your source file.
3. Configure cleanup behavior in Settings:
   * `dockit.publicExport.stripInternalMarker` *(default: `true`)* — Removes the `x-internal` property from surviving operations.
   * `dockit.publicExport.pruneUnusedComponents` *(default: `false`)* — Removes components that are no longer referenced after internal endpoints are stripped.

---

## Convert Between JSON and YAML

Run **DocKit: Convert OAS (JSON ↔ YAML)** (`dockit.convert`) to convert the active OpenAPI specification between `.json`/`.jsonc` and `.yaml`/`.yml` formats in a single step.

---

## Generate Code Snippets

Select any operation in the **OpenAPI Outline** (or place your cursor inside an operation) and run **DocKit: Generate Code Snippets** (`dockit.generateSnippets`) to generate ready-to-run request snippets in **cURL**, **Python (`requests`)**, **TypeScript / JavaScript (`fetch`)**, **Go (`net/http`)**, **Java (`HttpClient`)**, and **C# (`HttpClient`)** using the operation's method, server URL, path, headers, and request body schema.
