---
description: Navigate large OpenAPI specs with Outline, Search, Recursive References, and safe Leaf Editing
icon: compass
---

# Navigate & Edit Specs

DocKit eliminates manual scrolling through multi-thousand-line JSON and YAML files by indexing your OpenAPI document into an interactive AST-backed workspace.

## OpenAPI Outline

The **OpenAPI Outline** view in the **DocKit** sidebar displays the full hierarchy of the active specification:

* **Root Metadata:** `info` (title, version, description), `servers`, `tags`, and `externalDocs`.
* **Endpoints & Webhooks:** `paths` and OpenAPI 3.1+ `webhooks`, grouped by path/event and HTTP method (`GET`, `POST`, `PUT`, `DELETE`, `PATCH`, etc.), along with parameters, request bodies, and responses.
* **Reusable Components:** `components` (`schemas`, `responses`, `parameters`, `requestBodies`, `securitySchemes`, etc.) or Swagger 2.0 `definitions`.

### Outline Controls

Use the **Outline** toolbar or `...` menu to customize navigation:

* **Jump to Source:** Click any node to center the editor on its exact definition.
* **Follow Cursor** (`dockit.followCursor`): Automatically highlights the Outline node matching your current editor cursor position.
* **Filter on Type** (`dockit.filterOnType`): Start typing inside the Outline view to filter nodes immediately.
* **Sort By** (`dockit.outlineSortOrder`):
  * `position` — Source file order (default)
  * `name` — Alphabetical order
  * `category` — Grouped by OpenAPI structural type
* **Group by Tag** (`dockit.outlineGroupBy`): Clusters operations (including tagged webhooks) under their OpenAPI tags.

<figure><img src=".gitbook/assets/dockit-4-a1.gif" alt="DocKit Outline and Inspector sidebars"><figcaption>Navigating specifications with the OpenAPI Outline</figcaption></figure>

### OpenAPI 3.1 `webhooks` Support

In OpenAPI 3.1+, root-level `webhooks` define event names (such as `newPet`) that do not begin with a forward slash `/`. DocKit indexes `webhooks` alongside `paths` across:

* **OpenAPI Outline:** Displays webhook events and operations (including **Group by Tag** clustering).
* **References View:** Traces `$ref` schemas used inside webhook payloads back to their parent webhook operation.
* **Public Export & Validation:** Supports `x-internal` pruning and deprecated operation notices on webhooks.

---

## Search

The **Search** view in the **DocKit** sidebar provides fast, bounded substring search across large specifications (including 10 MB+ enterprise specs):

1. Open **DocKit → Search**.
2. Type an `operationId`, path fragment, schema name, or description keyword.
3. Click any matching key or scalar value to jump straight to its line in the editor.

---

## Recursive Reference Graph (`References` View)

Before editing or removing a shared schema, parameter, or response, inspect its full impact tree in **DocKit → References**:

1. Place your cursor on—or select in the Outline—any reusable component (e.g., `#/components/schemas/Pet`).
2. Inspect the two multi-hop dependency trees:
   * **Depends On (Downstream):** Nested schemas and components referenced by the selected item.
   * **Used By / Impact (Upstream):** Every schema and API operation (including webhooks) that depends on the selected item, traced recursively.
3. **Cycle Detection:** Recursive/self-referential schemas are detected automatically, labeled `(circular)`, and terminated without infinite loops.
4. **Breadcrumb Navigation:** When drilling into a component from an operation, a `Back to <Operation>` node lets you jump back to the enclosing operation.
5. Click any direct or nested node in either tree to jump directly to its definition (`dockit.revealPointer`).

---

## Summary View

Located in **DocKit: Inspector → Summary**, this panel shows contextual details for the currently selected node:

* Object property counts and child statistics.
* **Schema Type Distribution:** An interactive donut chart breaking down property types (`string`, `integer`, `object`, `array`, `boolean`, and OpenAPI 3.1 union types). The Inspector also formats OpenAPI 3.1 polymorphic type arrays (e.g., `string | null`) and OpenAPI 3.0 `nullable: true` schemas with a `(nullable)` suffix.
* Incoming and outgoing `$ref` counts.

---

## Editor `$ref` Navigation & OpenAPI IntelliSense

DocKit enhances the VS Code text editor directly for `.json`, `.jsonc`, and `.yaml`/`.yml` specifications:

* **`$ref` Go-to-Definition (`Ctrl+Click` / `F12`):** Click or press `F12` on any local `$ref` value (such as `#/components/schemas/Pet` or `#/definitions/Order`) to jump straight to its target declaration.
* **Peek Definition (`Alt+F12`):** Inspect or review the target schema inline without leaving your current line.
* **`$ref` Hover Previews:** Hover over any `$ref` value to see a summary card with the target component's type (including OpenAPI 3.1 type arrays and `nullable`), required fields, property list, enum values, and description.
* **OpenAPI IntelliSense:** Trigger completions (`Ctrl+Space`) for version-aware OpenAPI `2.0` / `3.0` / `3.1` keys, scalar enum values (`type`, `in`, `style`, `scheme`), and `#/components/...` / `#/definitions/...` `$ref` paths.

---

## Inline Leaf Editing

Edit scalar values (`summary`, `description`, `title`, `version`, booleans, numbers) directly from the Outline without risking broken indentation or invalid JSON escaping:

1. Hover over a scalar node in the **OpenAPI Outline** and click the **Edit** icon (or run **DocKit: Edit Value**).
2. Enter the updated value in the input box and press `Enter`.
3. DocKit updates the exact AST range in place while preserving surrounding formatting. All edits support standard VS Code undo (`Ctrl+Z` / `Cmd+Z`).

<figure><img src=".gitbook/assets/dockit-7-a2.gif" alt="Inline Leaf Editing in DocKit"><figcaption>Safe inline editing of scalar values</figcaption></figure>
