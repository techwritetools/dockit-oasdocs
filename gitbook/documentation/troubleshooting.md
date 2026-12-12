---
description: Common fixes, large-spec performance notes, and release changelog links
icon: comments-question
---

# Troubleshooting & Changelog

## Troubleshooting & FAQ

### The DocKit Inspector appears in the wrong sidebar

If **DocKit: Inspector** opens inside the left sidebar instead of on the right:

1. Run **View: Toggle Secondary Side Bar** from the Command Palette.
2. Drag the **DocKit: Inspector** icon onto the Secondary Side Bar. VS Code remembers this layout across sessions.

### Linting checks do not show any findings

Verify both settings in `.vscode/settings.json`:

1. `"dockit.linting.enabled": true`
2. `"dockit.linting.enabledRules"` contains at least one rule ID (e.g., `"dockit-paths-kebab-case"`). Because the allowlist is empty by default, enabling the linter without selecting rules produces no findings.

### Prose style findings do not appear

Prose style engines are opt-in. Enable one or more under `dockit.spellCheck.styles.*` (for example, `"dockit.spellCheck.styles.google": true`).

### Too many spelling warnings on technical specs

Set `"dockit.spellCheck.enabled": false` to silence dictionary spell-check squiggles while keeping Vale prose style checks, Spectral linting, and structural schema validation active. You can also add approved terms to `"dockit.spellCheck.words"`.

### A custom dictionary file is not loading

Confirm the following constraints:

* **Workspace Trust:** The workspace must be in **Trusted** mode (external dictionaries are blocked in Restricted Mode).
* **File Location:** The path must resolve inside the workspace folder (paths escaping via `../` are rejected).
* **Limits:** At most **2** `.txt` or `.json` files, each under **5 MB**, up to **100,000** total words.

### Performance on very large specifications (5–10+ MB)

All CPU-intensive validation, Spectral linting, and prose checks run in a dedicated background worker thread (`lintWorker`), keeping typing, Outline navigation, and Search responsive even on multi-megabyte enterprise specs.

---

## Release Notes & Changelog

* **VS Code Marketplace Changelog:** <https://marketplace.visualstudio.com/items/DocKit.oas-docs/changelog>

### Highlights in v0.5.0

* **Native Modern OpenAPI Preview** powered by an offline bundled Scalar API Reference with VS Code theme tokens, bi-directional editor sync, and inline audit warning badges.
* **Standalone HTML Documentation Export** (offline self-contained bundle, public-only offline bundle stripping `x-internal` endpoints, or lightweight CDN bundle).
* **Description Changelog with Schema Bubbling** (`DocKit: Generate Changelog`) with word-level prose diffing and interactive tag/element filtering.
* **Issues & Audit Report** (`DocKit: Generate Issues & Audit Report`) with interactive filtering and API Quality Health Score.
* **Recursive Reference Graph** with multi-hop Upstream/Downstream trees, `(circular)` cycle detection, and `Back to <Operation>` breadcrumb navigation.
* **Configurable Spell Checking** (`dockit.spellCheck.enabled` toggle with immediate diagnostic refresh) and **OpenAPI 3.1 `webhooks` & polymorphic type/nullable** support across Outline, Inspector, Reference Graph, Public Export, and Validation.
* **Sanitized Audit Error Messages & Normalized Severities:** Fixed `[object Object]` error messages in schema validation and Spectral linting, and standardized `[Prose/*]` / `[OAS/*]` category tags and severity badges.
