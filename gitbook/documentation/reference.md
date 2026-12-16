---
description: Complete reference for DocKit settings and Command Palette commands
icon: sliders
---

# Settings & Commands Reference

## Extension Settings (`settings.json`)

Configure DocKit in your VS Code User or Workspace `.vscode/settings.json`:

| Setting | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `dockit.validateOnSave` | `boolean` | `true` | Run OpenAPI validation when a spec file is saved. |
| `dockit.showValuePreviews` | `boolean` | `true` | Show scalar value previews next to Outline tree nodes. |
| `dockit.followCursor` | `boolean` | `false` | Automatically reveal the active editor node in the Outline. |
| `dockit.filterOnType` | `boolean` | `true` | Enable typing directly in the Outline to filter nodes. |
| `dockit.outlineSortOrder` | `string` | `"position"` | Sort order for Outline nodes (`"position"`, `"name"`, `"category"`). |
| `dockit.outlineGroupBy` | `string` | `"none"` | Group endpoints under tags (`"none"`, `"tag"`). |
| `dockit.publicExport.internalExtension` | `string` | `"x-internal"` | Vendor extension key marking operations/paths/webhooks as internal. |
| `dockit.publicExport.stripInternalMarker` | `boolean` | `true` | Remove the internal marker key from surviving items in exported public specs. |
| `dockit.publicExport.pruneUnusedComponents` | `boolean` | `false` | Delete components that become unreferenced after stripping internal endpoints. |
| `dockit.linting.enabled` | `boolean` | `false` | Enable Spectral & custom `dockit-*` governance linting. |
| `dockit.linting.enabledRules` | `string[]` | `[]` | Allowlist of rule IDs to run when linting is enabled. |
| `dockit.spellCheck.enabled` | `boolean` | `true` | Enable or disable dictionary spell checking. |
| `dockit.spellCheck.words` | `string[]` | `[]` | Additional words accepted by the spell checker. |
| `dockit.spellCheck.customDictionaries` | `string[]` | `[]` | Up to 2 `.txt` or `.json` word-list paths inside the workspace. |
| `dockit.spellCheck.styles.google` | `boolean` | `false` | Enable Google developer documentation style checks. |
| `dockit.spellCheck.styles.microsoft` | `boolean` | `false` | Enable Microsoft Writing Style Guide checks. |
| `dockit.spellCheck.styles.ibm` | `boolean` | `false` | Enable IBM Style checks. |
| `dockit.spellCheck.styles.writeGood` | `boolean` | `false` | Enable write-good readability checks. |
| `dockit.spellCheck.styles.alex` | `boolean` | `false` | Enable alex inclusive-language checks. |

---

## Command Palette Commands

Open the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`) and search for **DocKit**:

| Command Title | Command ID | Purpose |
| :--- | :--- | :--- |
| **DocKit: Open OpenAPI Preview** | `dockit.openPreview` | Open the live Scalar API Reference preview panel. |
| **DocKit: Export OpenAPI Documentation (HTML)** | `dockit.exportPreviewHtml` | Export standalone offline or CDN HTML documentation. |
| **DocKit: Export Public Spec (Remove Internal Endpoints)** | `dockit.exportPublicSpec` | Strip internal endpoints and write a `.public` spec file. |
| **DocKit: Generate Changelog** | `dockit.generateChangelog` | Diff structural contract changes and prose descriptions against a file or Git ref. |
| **DocKit: Generate Issues & Audit Report** | `dockit.exportIssuesReport` | Export filtered diagnostics and Health Score to Markdown. |
| **DocKit: Validate OpenAPI Document** | `dockit.validate` | Run structural OpenAPI/Swagger validation on demand. |
| **DocKit: Lint OAS File** | `dockit.lint` | Run enabled Spectral and `dockit-*` governance rules on demand. |
| **DocKit: Open Rules Reference** | `dockit.openRulesReference` | Open the browsable catalog of all linting and style rules. |
| **DocKit: Check Spelling** | `dockit.checkSpelling` | Run spelling and enabled prose style checks on demand. |
| **DocKit: Convert OAS (JSON ↔ YAML)** | `dockit.convert` | Convert the active spec between JSON and YAML. |
| **DocKit: Generate Code Snippets** | `dockit.generateSnippets` | Generate cURL, Python, JS/TS, Go, Java, and C# snippets for an operation. |
| **DocKit: Edit Value** | `dockit.editValue` | Edit a scalar leaf value inline from the Outline. |
| **DocKit: Refresh** | `dockit.refresh` | Re-parse the active specification and refresh all DocKit views. |
| **DocKit: Show DocKit** | `dockit.showWorkspace` | Focus the DocKit primary sidebar. |
| **DocKit: Show DocKit Inspector** | `dockit.showInspector` | Focus the DocKit: Inspector sidebar. |
