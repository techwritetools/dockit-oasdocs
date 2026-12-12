---
description: Dictionary spell checking, custom technical dictionaries, Vale-compatible prose style guides, and inline Quick Fixes
icon: spell-check
---

# Prose & Documentation Quality

DocKit extracts natural-language `title`, `summary`, and `description` fields while ignoring code blocks, URLs, and schema identifiers. Findings appear in **DocKit: Inspector → All Issues** and the VS Code **Problems** panel under `[Prose/Spelling]` and `[Prose/Style]`.

* **Spell Checking (`dockit.spellCheck.enabled`):** Enabled by default using a consolidated ~125,000-word English + software/API dictionary plus terminology casing checks (e.g., `oauth` → `OAuth`). Set `"dockit.spellCheck.enabled": false` on code-heavy specs to reduce noise while keeping style and schema checks active. Changing any `dockit.spellCheck.*` setting immediately refreshes diagnostics on the active editor.
* **Prose Style Rules (Opt-In):** Enable any combination of style guides under `dockit.spellCheck.styles.*`:
  * `google` — Google developer documentation style
  * `microsoft` — Microsoft Writing Style Guide
  * `ibm` — IBM Style
  * `writeGood` — Readability (passive voice, weasel words, clichés)
  * `alex` — Inclusive language
* **Quick Fixes (Code Actions):** For `[Prose/Spelling]` and `[Prose/Style]` diagnostics that suggest a replacement, click the VS Code lightbulb (or press `Ctrl+.` / `Cmd+.`) and select **Change to '...'** to apply the fix inline.
* **Custom Words & Dictionaries:**
  * Add inline exceptions to `"dockit.spellCheck.words"`.
  * Point `"dockit.spellCheck.customDictionaries"` to up to **2** `.txt` or `.json` files inside your workspace (max 5 MB each, up to 100,000 words total).
  * **Supported Formats:** `.txt` files accept one word per line (`#` and `//` comments are ignored); `.json` files must be a flat JSON array of strings (e.g., `["oauth", "webhook", "petstore"]`).

```json
// Example .vscode/settings.json
{
  "dockit.spellCheck.words": ["petstore", "immich"],
  "dockit.spellCheck.customDictionaries": [".vscode/api-terms.txt"]
}
```

<figure><img src=".gitbook/assets/dockit-5-a2.gif" alt="Configuring DocKit prose style checks"><figcaption>Enabling prose style checks in Settings</figcaption></figure>
