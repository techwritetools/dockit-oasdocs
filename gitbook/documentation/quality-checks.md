---
description: Centralized OpenAPI quality assurance, Audit Reports with Quality Health Scores, and Description Changelogs
icon: shield-check
---

# OpenAPI Quality Assurance

DocKit runs all quality checks in a background worker thread and consolidates findings into **DocKit: Inspector → All Issues** as well as the VS Code **Problems** panel.

Each finding is tagged with its category and normalized severity indicator (`🔴 Error`, `🟡 Warning`, `🔵 Info`, `💡 Hint`):

* **`[OAS/Schema]`** — Structural OpenAPI / Swagger schema validation (`@scalar/openapi-parser`) and deprecation notices.
* **`[OAS/Lint]`** — Spectral OAS rules and DocKit governance rules (`dockit-*`).
* **`[Prose/Spelling]`** — Dictionary spell checking and technical terminology checks.
* **`[Prose/Style]`** — Vale-compatible prose style checks (Google, Microsoft, IBM, write-good, Alex).

<figure><img src=".gitbook/assets/dockit-6-a1.gif" alt="Reviewing validation, linting, spelling, and style issues"><figcaption>All Issues view in DocKit: Inspector</figcaption></figure>

### Live Quality Checks

* **[Spec Validation & Governance](spec-validation-and-governance.md)** — Structural OpenAPI/Swagger schema validation, Spectral linting, and 19 custom `dockit-*` governance rules.
* **[Prose & Documentation Quality](prose-and-documentation-quality.md)** — Dictionary spell checking, custom dictionaries, Vale-compatible prose style guides, and inline Quick Fixes.

---

## 1. Issues & Audit Report

Click the **Export Issues Report** icon in the **All Issues** view title bar (or run **DocKit: Generate Issues & Audit Report** / `dockit.exportIssuesReport`) to export a clean, tabular Markdown audit report:

* **3-Step Interactive Filter:** Choose which **Categories** (`OAS/Schema`, `OAS/Lint`, `Prose/Spelling`, `Prose/Style`), **Severities** (`Error`, `Warning`, `Information`, `Hint`), and **Path/Rule** substrings to include.
* **Quality Health Score:** Calculates a 0–100% score and letter grade (`A+` 95–100%, `A` 90–94.9%, `B` 80–89.9%, `C` 70–79.9%, `D` 60–69.9%, `F` < 60%) for release sign-off.

---

## 2. Description Changelog (with Schema Bubbling)

Run **DocKit: Generate Changelog** (`dockit.generateChangelog`) to compare the active OpenAPI spec against an earlier baseline file:

1. Select a baseline `.yaml`, `.yml`, `.json`, or `.jsonc` OpenAPI file from the file picker.
2. Optionally filter which **Tags** and **Element Types** to include in the output.
3. DocKit generates a structured Markdown document with word-level prose diffs (`summary` and `description` changes) organized by `Tag → Endpoint → Fields`.
4. **Schema Bubbling:** Edits to reusable component schemas and nested properties automatically bubble up to every referencing operation with full breadcrumb trails (e.g., `Pet → NewPet → POST /pets`).
