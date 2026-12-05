---
description: Structural OpenAPI & Swagger schema validation, Spectral linting, and 19 custom DocKit governance rules
icon: shield-check
---

# Spec Validation & Governance

DocKit verifies that your OpenAPI specifications are structurally valid and conform to your team's API design, security, and naming standards. Findings appear in **DocKit: Inspector → All Issues** and the VS Code **Problems** panel under `[OAS/Schema]` and `[OAS/Lint]`.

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
