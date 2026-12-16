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

## 2. Structural & Description Changelog (with Schema Bubbling)

Run **DocKit: Generate Changelog** (`dockit.generateChangelog`) to compare the active OpenAPI spec against either a **local baseline file** or a **Git ref** (`main`, tag, or commit SHA):

1. Choose a baseline source: **Select Local OpenAPI File...** or **Compare Against Git Ref...**.
2. Filter which **Tags** and **Change Types** (Structural & Breaking-Change Diff, Summaries & Descriptions, Parameters/Responses, Nested Schema Bubbled Changes) to include.
3. **Structural & Breaking-Change Diff:** DocKit's built-in diff engine categorizes API contract changes (removed endpoints, new required parameters/fields, narrowed types/enums, tightened constraints, removed `2xx` responses) into **🔴 Breaking**, **🟡 Potentially Breaking**, and **🟢 Non-Breaking**—100% locally with zero external tools.
4. **Word-Level Prose Diffs & Schema Bubbling:** DocKit generates word-level `summary` and `description` diffs organized by `Tag → Endpoint → Fields`, and edits to reusable component schemas automatically bubble up to every referencing operation with full breadcrumb trails (e.g., `Pet → NewPet → POST /pets`).
