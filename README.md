# DocKit: OpenAPI Documentation Toolkit for Visual Studio Code

DocKit is a Visual Studio Code extension for navigating, editing, previewing, and quality-checking OpenAPI specifications. Built for technical writers and API teams, it works **100% locally and offline**—no external CLI tools or cloud services required.

![DocKit User Interface](./images/dockit-ui.gif)

## At a Glance

With DocKit, you can:

- **Navigate large specs effortlessly** with an interactive OpenAPI Outline, instant Search, and a multi-hop **References** impact tree.
- **Edit descriptions safely** using inline **Leaf Editing** without hunting through thousands of lines of YAML or JSON.
- **Preview & export docs** with an embedded, theme-synced **Scalar OpenAPI Preview** and one-click **Standalone HTML** export.
- **Catch schema, governance, and prose issues** in real time (`[OAS/Schema]`, `[OAS/Lint]`, `[Prose/Spelling]`, `[Prose/Style]`).
- **Generate release artifacts** including filtered **Markdown Audit Reports** (with a Quality Health Score) and **Description Changelogs**.

---

## Requirements & Installation

- **Visual Studio Code `1.118.0`** or later.
- **No external runtime requirements** — validation, linting, spelling, style checks, and preview all run locally.

Install DocKit from the VS Code Marketplace by searching for **DocKit**, or run:

```text
code --install-extension dockit.oas-docs
```

## Who Is DocKit For?

DocKit is designed primarily for **technical writers editing existing OpenAPI specifications**, and is equally useful for developers, API architects, product managers, and API owners reviewing specs before release.

## Documentation

See the **[DocKit User Guide](https://techwritingtools.gitbook.io/dockit/documentation)** for step-by-step workflows, rule catalogs, and configuration examples.

## Supported Specifications & File Formats

- **OpenAPI `3.1.0`–`3.1.2`**
- **OpenAPI `3.0.0`–`3.0.4`**
- **OpenAPI `2.0` (Swagger 2.0)**

Supported file extensions: `.json`, `.jsonc`, `.yaml`, and `.yml`.

---

## Getting Started

1. Click the **DocKit** icon in the VS Code Activity Bar.
2. Open an OpenAPI specification file (`.yaml`, `.yml`, `.json`, or `.jsonc`).
3. *(Optional)* Open the Secondary Side Bar (`View: Toggle Secondary Side Bar` via `Ctrl+Shift+P` / `Cmd+Shift+P`) and drag **DocKit: Inspector** there so you can view the Outline on the left and the Inspector on the right.
4. Click the **Preview** icon in the editor title bar (or run **`DocKit: Open OpenAPI Preview`**) to inspect rendered API docs side-by-side.

---

## Features

### 1. Navigate & Edit Large Specs

DocKit adds two complementary sidebars around your editor:

- **DocKit (Primary Sidebar):** Houses **OpenAPI Outline**, **Search**, and **References**.
- **DocKit: Inspector (Secondary Sidebar):** Houses **Summary** and **All Issues** for contextual analysis.

#### OpenAPI Outline
Browse the full tree of your specification and click any node to jump straight to its line in the editor. You can:
- follow the editor cursor automatically in the Outline;
- filter nodes as you type;
- sort by source position, name, or category;
- group endpoints by OpenAPI tag.

#### Search
Search across keys, paths, and scalar values in the active file. Selecting a result jumps directly to that location in the editor and updates the Inspector.

#### Recursive Reference Graph (`References`)
Select any schema or component to inspect its multi-hop `$ref` relationships with built-in cycle detection:
- **Depends On:** Downstream schemas and components referenced by the selected item.
- **Used By / Impact:** Upstream endpoints and schemas affected if you change the selected item.

Every nested node in the reference tree is clickable and jumps straight to its definition.

#### Safe Leaf Editing
Click the **✎ (Edit)** action on any scalar node (such as `summary`, `description`, numbers, or booleans) in the OpenAPI Outline to edit its value cleanly without manually locating it in the source file. Structural edits (adding or removing objects/properties) remain in the source editor.

#### Inspector Summary
Select any node to view property counts, child counts, reference counts, and the distribution of property value types.

---

### 2. Preview & Export Documentation

#### Native Modern OpenAPI Preview
Run **`DocKit: Open OpenAPI Preview`** to render your spec using an offline, embedded **Scalar API Reference** styled with your active VS Code theme.
- **Bi-directional sync:** Scrolling or selecting endpoints stays in sync between the editor and preview.
- **Inline audit badges:** Endpoints with validation, lint, or prose issues display warning badges directly in the preview.

#### Standalone HTML Export
Run **`DocKit: Export OpenAPI Documentation (HTML)`** to bundle your rendered API documentation into a single, self-contained HTML file you can share or host anywhere.

#### Export a Public Spec
Run **`DocKit: Export Public Spec (Remove Internal Endpoints)`** to generate a clean copy of your spec with internal operations or paths (marked with `x-internal` by default) stripped out—without modifying your source file. Optionally prune unreachable components via `dockit.publicExport.pruneUnusedComponents`.

#### JSON ↔ YAML Conversion & Code Snippets
- **Convert formats:** Run **`DocKit: Convert OAS (JSON ↔ YAML)`** to create a converted copy of the active spec without altering the original.
- **Generate snippets:** Run **`DocKit: Generate Code Snippets`** to create **cURL** and **Python (`requests`)** request snippets for OpenAPI 3.x operations.

---

### 3. Quality Assurance & Reporting

DocKit runs quality checks in a background worker thread and consolidates all findings in **DocKit: Inspector → All Issues** and the VS Code **Problems** panel, tagged by category:

| Tag | What It Checks |
| :--- | :--- |
| **`[OAS/Schema]`** | Structural OpenAPI 3.1 / 3.0 / Swagger 2.0 schema validation and deprecation notices. |
| **`[OAS/Lint]`** | Stoplight `spectral:oas` rules and 19 optional `dockit-*` API governance rules. |
| **`[Prose/Spelling]`** | Dictionary spell checking and API/technical terminology casing (e.g., `oauth` → `OAuth`). |
| **`[Prose/Style]`** | Vale-compatible prose style guides (Google, Microsoft, IBM, write-good, alex). |

#### Spec Validation & Governance Linting
- **Schema Validation:** Enabled on save by default (`dockit.validateOnSave`) and supports both JSON and YAML specs.
- **API Governance Linting (Opt-In):** Enable `dockit.linting.enabled` and pick rules in `dockit.linting.enabledRules` from `spectral:oas` or DocKit's **19 custom `dockit-*` governance rules** (covering REST URLs, security, naming, DX, and deprecation). Run **`DocKit: Open Rules Reference`** to browse all available rules.

#### Prose & Documentation Quality
DocKit extracts natural-language `title`, `summary`, and `description` text while ignoring code blocks, URLs, and schema identifiers:
- **Spell Checking (On by Default):** Uses a ~125,000-word English + software/API dictionary. Add project terms via `dockit.spellCheck.words` or up to two custom `.txt`/`.json` dictionary files (`dockit.spellCheck.customDictionaries`), or toggle spell checking off on code-heavy specs with `dockit.spellCheck.enabled`.
- **Prose Style Guides (Opt-In):** Independently enable **Google**, **Microsoft**, **IBM**, **write-good**, or **alex** style rules.
- **Inline Quick Fixes:** Press `Ctrl+.` / `Cmd+.` (or click the lightbulb) on supported spelling and style suggestions to apply replacements in one click.

#### Issues & Audit Report
Run **`DocKit: Generate Issues & Audit Report`** (or click **Export Issues Report** in **All Issues**) to export a tabular Markdown audit report. Filter interactively by **Category**, **Severity**, and **Path/Rule**, complete with an executive summary and a **0–100% Quality Health Score** (`A+` to `F`) for release sign-off.

#### Description Changelog (with Schema Bubbling)
Run **`DocKit: Generate Changelog`** to compare the active spec against an earlier baseline file. DocKit produces a Markdown changelog with word-level `summary` and `description` diffs grouped by endpoint—and automatically **bubbles edits in reusable component schemas** up to every referencing operation with full breadcrumb trails (e.g., `Pet → NewPet → POST /pets`).

---

## Commands

Run any command from the VS Code Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`):

| Command | Description |
| :--- | :--- |
| `DocKit: Open OpenAPI Preview` | Open the embedded Scalar API Reference preview. |
| `DocKit: Export OpenAPI Documentation (HTML)` | Export a standalone HTML documentation file. |
| `DocKit: Validate OpenAPI Document` | Validate the active OpenAPI specification. |
| `DocKit: Lint OAS File` | Run the linting rules selected in `dockit.linting.enabledRules`. |
| `DocKit: Open Rules Reference` | Browse all available linting rules, style sets, and their status. |
| `DocKit: Check Spelling` | Check spelling, terminology, and enabled prose style rules. |
| `DocKit: Generate Issues & Audit Report` | Export a filtered Markdown audit report with a Quality Health Score. |
| `DocKit: Generate Changelog` | Generate a word-level prose changelog against a baseline spec. |
| `DocKit: Export Public Spec (Remove Internal Endpoints)` | Export a copy with internal operations/paths removed. |
| `DocKit: Convert OAS (JSON ↔ YAML)` | Convert the active specification between JSON and YAML. |
| `DocKit: Generate Code Snippets` | Generate cURL and Python (`requests`) snippets for OAS 3.x operations. |
| `DocKit: Show DocKit` / `Show DocKit Inspector` | Open the DocKit sidebars. |
| `DocKit: Follow Cursor` / `Filter on Type` / `Sort By: …` / `Group by Tag` | Customize OpenAPI Outline behavior. |

---

## Configuration

Open **VS Code Settings** (`Preferences: Open Settings (UI)`) and search for `dockit`:

| Setting | Default | Description |
| :--- | :--- | :--- |
| `dockit.validateOnSave` | `true` | Validate the specification when it is saved. |
| `dockit.showValuePreviews` | `true` | Show scalar value previews next to Outline nodes. |
| `dockit.followCursor` | `false` | Reveal the node corresponding to the editor cursor in the Outline. |
| `dockit.filterOnType` | `true` | Filter the Outline as you type. |
| `dockit.outlineSortOrder` | `"position"` | Sort the Outline by `position`, `name`, or `category`. |
| `dockit.outlineGroupBy` | `"none"` | Group endpoints by tag when set to `"tag"`. |
| `dockit.linting.enabled` | `false` | Enable API governance linting. |
| `dockit.linting.enabledRules` | `[]` | Select individual Spectral and `dockit-*` rules to run. |
| `dockit.spellCheck.enabled` | `true` | Enable dictionary spell checking (disable to keep only style/schema checks). |
| `dockit.spellCheck.words` | `[]` | Inline words the spell checker should always accept. |
| `dockit.spellCheck.customDictionaries` | `[]` | Paths to up to 2 custom `.txt` or `.json` dictionary files inside the workspace. |
| `dockit.spellCheck.styles.google` | `false` | Enable Google developer documentation style checks. |
| `dockit.spellCheck.styles.microsoft` | `false` | Enable Microsoft Writing Style Guide checks. |
| `dockit.spellCheck.styles.ibm` | `false` | Enable IBM Style checks. |
| `dockit.spellCheck.styles.writeGood` | `false` | Enable write-good readability checks. |
| `dockit.spellCheck.styles.alex` | `false` | Enable alex inclusive-language checks. |
| `dockit.publicExport.internalExtension` | `"x-internal"` | Vendor extension marking internal operations or paths. |
| `dockit.publicExport.stripInternalMarker` | `true` | Remove the internal marker from surviving operations in the exported copy. |
| `dockit.publicExport.pruneUnusedComponents` | `false` | Remove components proven unreachable after internal operations are removed. |

For custom dictionary formats, security restrictions, and full rule details, see the **[DocKit User Guide](https://techwritingtools.gitbook.io/dockit/documentation)**.

---

## Known Limitations

- Very large specifications (5 MB or larger) may take a few seconds to build the initial Outline and lint pass. Linting runs in a background worker so the editor remains responsive.
- Code snippet generation supports OpenAPI 3.x only.

## Open-Source Technologies & Attributions

DocKit incorporates the following open-source technologies and data:

- **Stoplight Spectral** for API linting.
- **Scalar OpenAPI tools** for specification parsing, validation, preview rendering, and code snippet generation.
- **OpenAPI Specification schemas** for version-aware JSON validation and autocomplete.
- **Textlint Kernel** for spelling and terminology checks.
- Other libraries, including `ajv`, `jsonc-parser`, and `yaml`.
- **Spell-check word lists** from SCOWL (via `dictionary-en`), `@cspell/dict-software-terms`, `textlint-rule-terminology`, and DocKit's REST/OpenAPI term lists.
- **Prose style rules** adapted from the Vale community style sets: write-good, alex, Google, Microsoft, and IBM.

The DocKit extension UI and integration code are proprietary. Third-party software remains subject to its respective licenses and copyright notices. See `THIRD_PARTY_NOTICES.txt` in the extension distribution for the complete list of bundled dependencies and required notices.

## Feedback & Support

- **Documentation:** [DocKit User Guide](https://techwritingtools.gitbook.io/dockit/documentation)
- **Bugs & feature requests:** [GitHub issues](https://github.com/techwritetools/dockit-oasdocs/issues/new)
- **Direct support:** [Manu Kumar](mailto:manukumar_26@outlook.com)
- [LinkedIn](https://www.linkedin.com/in/manukumar1729/)
