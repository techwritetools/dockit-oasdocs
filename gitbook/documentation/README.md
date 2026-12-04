---
description: User Guide for DocKit v0.5.0
icon: rocket
---

# Getting Started

[DocKit](https://marketplace.visualstudio.com/items?itemName=DocKit.oas-docs) is a Visual Studio Code extension for reviewing, editing, previewing, and auditing OpenAPI specifications. It helps technical writers, developers, and API owners navigate large specifications, edit documentation safely, enforce governance and prose quality rules, and publish clean API docs.

{% hint style="info" %}
All validation, Spectral linting, spelling, style checks, and OpenAPI previews run **100% locally and offline** inside VS Code—no external runtimes or cloud accounts are required.
{% endhint %}

## Requirements & Supported Specifications

* **Visual Studio Code:** `1.118.0` or later.
* **Supported Specifications:**
  * **OpenAPI 3.1.0 – 3.1.2** (including root-level `webhooks` and native type arrays)
  * **OpenAPI 3.0.0 – 3.0.4**
  * **OpenAPI 2.0 (Swagger 2.0)**
* **Supported File Formats:** `.json`, `.jsonc`, `.yaml`, and `.yml`.

## Installation

### From the VS Code Marketplace

1. Open VS Code and open the Extensions view (`Ctrl+Shift+X` on Windows/Linux, `Cmd+Shift+X` on macOS).
2. Search for **DocKit** (or `dockit.oas-docs`).
3. Click **Install**.

<figure><img src=".gitbook/assets/dockit-1-a2.gif" alt="Installing DocKit from the VS Code Marketplace"><figcaption>Install DocKit from the VS Code Marketplace</figcaption></figure>

### From the Command Line

```bash
code --install-extension dockit.oas-docs
```

## Workspace Layout

DocKit activates automatically when you open an OpenAPI or Swagger file and provides two complementary sidebars:

* **DocKit** *(Primary Sidebar)*: **OpenAPI Outline**, **Search**, and **References**.
* **DocKit: Inspector** *(Secondary Sidebar)*: **Summary** (property counts, schema type chart, reference counts) and **All Issues** (schema validation, Spectral lint, spelling, and prose style diagnostics).

{% hint style="tip" %}
If **DocKit: Inspector** opens in the left sidebar, open the Secondary Side Bar (`View: Toggle Secondary Side Bar`) and drag the **DocKit: Inspector** icon onto it so both sidebars stay visible alongside your editor. VS Code remembers this layout.
{% endhint %}

<figure><img src=".gitbook/assets/dockit-3-a2.gif" alt="Moving DocKit: Inspector to the Secondary Side Bar"><figcaption>Move DocKit: Inspector to the Secondary Side Bar</figcaption></figure>

<figure><img src=".gitbook/assets/dockit-ui-sidebars.png" alt="DocKit dual-sidebar workspace layout"><figcaption>DocKit Primary Sidebar and DocKit: Inspector Secondary Sidebar</figcaption></figure>

### Quick-Access Toolbar & Context Menus

When an OpenAPI `.json`, `.jsonc`, `.yaml`, or `.yml` file is active, DocKit also adds:

* **Editor Title Bar Buttons:** One-click icons to **Show DocKit**, **Show DocKit Inspector**, **Open OpenAPI Preview**, and **Export OpenAPI Documentation (HTML)**.
* **Editor Right-Click Context Menu:** Quick access to **Validate OpenAPI Document**, **Convert OAS (JSON ↔ YAML)**, and **Export Public Spec**.
