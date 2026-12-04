---
description: Structural validation, Spectral governance linting, Vale prose styles, spell checking, Audit Reports, and Description Changelogs
icon: shield-check
---

# Validate, Lint & Prose Checks

DocKit runs all quality checks in a background worker thread and consolidates findings into **DocKit: Inspector → All Issues** as well as the VS Code **Problems** panel.

Each finding is tagged with its category:

* **`[OAS/Schema]`** — Structural OpenAPI / Swagger schema validation (`@scalar/openapi-parser`) and deprecation notices.
* **`[OAS/Lint]`** — Spectral OAS rules and DocKit governance rules (`dockit-*`).
* **`[Prose/Spelling]`** — Dictionary spell checking and technical terminology checks.
* **`[Prose/Style]`** — Vale-compatible prose style checks (Google, Microsoft, IBM, write-good, Alex).

<figure><img src=".gitbook/assets/dockit-6-a1.gif" alt="Reviewing validation, linting, spelling, and style issues"><figcaption>All Issues view in DocKit: Inspector</figcaption></figure>

---

## 1. Structural Schema Validation

* Runs automatically when you save a spec (`"dockit.validateOnSave": true`) or on demand via **DocKit: Validate OpenAPI Document**.
* Validates OpenAPI 3.1.x, 3.0.x, and Swagger 2.0 documents, including webhook operations and native OAS 3.1 type arrays.

---

## 2. Spectral & Governance Linting (Opt-In)

API linting is **disabled by default** so you only enforce the rules your team chooses:

1. Enable linting: `"dockit.linting.enabled": true`.
2. Add rule IDs to `"dockit.linting.enabledRules"` (choose from built-in `spectral:oas` rules or DocKit's 19 `dockit-*` governance rules).
3. Run **DocKit: Open Rules Reference** to browse all available rules, descriptions, and current status, or run **DocKit: Lint OAS File** on demand.

### All 19 Custom Governance Rules (`dockit-*`)

DocKit extends the built-in `spectral:oas` ruleset (56 standard OpenAPI rules) with **19** custom governance rules:

| Rule ID | Category | Severity | Summary |
| :--- | :--- | :---: | :--- |
| `dockit-paths-kebab-case` | URL & REST | `error` | Path segments must use kebab-case (e.g., `/user-profiles`). |
| `dockit-path-contains-version` | URL & REST | `error` | Paths must include a major version prefix (e.g., `/v1/...`). |
| `dockit-no-crud-verbs-in-paths` | URL & REST | `error` | Paths must not contain CRUD verbs (`/get`, `/create`, `/update`, `/delete`, `/add`, `/remove`). |
| `dockit-no-numeric-ids-in-paths` | URL & REST | `error` | Paths must use template parameters (`{id}`) instead of hardcoded numeric IDs. |
| `dockit-no-http-basic-auth` | Security | `error` | Prohibits HTTP Basic authentication in `securitySchemes`. |
| `dockit-require-servers-https` | Security | `error` | All `servers[*].url` entries must use `https://`. |
| `dockit-no-x-headers` | Security | `warn` | Header parameters must not start with `X-` / `x-` (RFC 6648). |
| `dockit-no-unconstrained-additional-properties` | Security | `error` | Component schemas must explicitly set `additionalProperties`. |
| `dockit-require-uuid-format-for-ids` | Security | `warn` | Properties named `id` or ending in `_id` should specify `format: uuid`. |
| `dockit-require-jwt-bearer-format` | Security | `warn` | HTTP `bearer` security schemes should specify `bearerFormat` (e.g., `JWT`). |
| `dockit-array-schema-has-max-items` | Security | `warn` | Array schemas should define `maxItems` to prevent unbounded payloads. |
| `dockit-schema-names-pascal-case` | Naming | `error` | Component schema names must use `PascalCase` (e.g., `UserProfile`). |
| `dockit-property-camel-case` | Naming | `error` | Schema property names must use `camelCase` (e.g., `firstName`). |
| `dockit-require-json-content-type` | Schema | `error` | `2xx`/`4xx`/`5xx` response content blocks must define `application/json`. |
| `dockit-require-operation-summary` | DX / Docs | `error` | Every operation must define a `summary`. |
| `dockit-define-error-response-400` | DX / Docs | `error` | Every operation must explicitly declare a `400` response. |
| `dockit-require-rate-limit-headers` | DX / Docs | `warn` | `2xx` and `4xx` responses with headers should declare `RateLimit-Limit`. |
| `dockit-require-schema-example` | DX / Docs | `warn` | Component schemas should provide an `example`. |
| `dockit-deprecated-operation-has-description` | Lifecycle | `error` | Deprecated operations must include migration/sunset guidance in `description`. |

---

## 3. Prose Style, Spell Checking & Quick Fixes

DocKit extracts natural-language `title`, `summary`, and `description` fields while ignoring code blocks, URLs, and schema identifiers.

* **Spell Checking (`dockit.spellCheck.enabled`):** Enabled by default using a consolidated ~125,000-word English + software/API dictionary plus terminology casing checks (e.g., `oauth` → `OAuth`). Set `"dockit.spellCheck.enabled": false` on code-heavy specs to reduce noise while keeping style and schema checks active.
* **Prose Style Rules (Opt-In):** Enable any combination of style guides under `dockit.spellCheck.styles.*`:
  * `google` — Google developer documentation style
  * `microsoft` — Microsoft Writing Style Guide
  * `ibm` — IBM Style
  * `writeGood` — Readability (passive voice, weasel words, clichés)
  * `alex` — Inclusive language
* **Quick Fixes (Code Actions):** For `[Prose/Spelling]` and `[Prose/Style]` diagnostics that suggest a replacement, click the VS Code lightbulb (or press `Ctrl+.` / `Cmd+.`) and select **Change to '...'** to apply the fix inline.
* **Custom Words & Dictionaries:**
  * Add inline exceptions to `"dockit.spellCheck.words"`.
  * Point `"dockit.spellCheck.customDictionaries"` to up to **2** `.txt`, `.json`, or `.dic` files inside your workspace (max 5 MB each, up to 100,000 words total).
  * **Supported Formats:** `.txt`/`.dic` files accept one word per line (`#` and `//` comments are ignored); `.json` files must be a flat JSON array of strings (e.g., `["oauth", "webhook", "petstore"]`).

```json
// Example .vscode/settings.json
{
  "dockit.spellCheck.words": ["petstore", "immich"],
  "dockit.spellCheck.customDictionaries": [".vscode/api-terms.txt"]
}
```

<figure><img src=".gitbook/assets/dockit-5-a2.gif" alt="Configuring DocKit prose style checks"><figcaption>Enabling prose style checks in Settings</figcaption></figure>

---

## 4. Issues & Audit Report

Click the **Export Issues Report** icon in the **All Issues** view title bar (or run **DocKit: Generate Issues & Audit Report** / `dockit.exportIssuesReport`) to export a clean, tabular Markdown audit report:

* **3-Step Interactive Filter:** Choose which **Categories** (`OAS/Schema`, `OAS/Lint`, `Prose/Spelling`, `Prose/Style`), **Severities** (`Error`, `Warning`, `Information`, `Hint`), and **Path/Rule** substrings to include.
* **Quality Health Score:** Calculates a 0–100% score and letter grade (`A+` 95–100%, `A` 90–94.9%, `B` 80–89.9%, `C` 70–79.9%, `D` 60–69.9%, `F` < 60%) for release sign-off.

---

## 5. Description Changelog (with Schema Bubbling)

Run **DocKit: Generate Changelog** (`dockit.generateChangelog`) to compare the active OpenAPI spec against an earlier baseline file:

1. Select a baseline `.yaml`, `.yml`, `.json`, or `.jsonc` OpenAPI file from the file picker.
2. DocKit generates a structured Markdown document with word-level prose diffs (`summary` and `description` changes) grouped by endpoint/tag.
3. **Schema Bubbling:** Edits to reusable component schemas and nested properties automatically bubble up to every referencing operation with full breadcrumb trails (e.g., `Pet → NewPet → POST /pets`).
