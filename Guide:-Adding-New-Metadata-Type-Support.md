> This guide explains how to add support for a new Salesforce metadata type to the VS Code extension.

---

## 1. Create Metadata Openers

📁 Create two files inside `src/openers/<newmetadata>/`:

### `helpers.ts`

* Define:

  * `registerHandlers()`
  * `open()`
  * `resolvePath()`
* Build Lightning URLs for both edit and view modes.

### `retriever.ts`

* Use `retrieve<T>()` from `salesforce/data/service.ts`
* Provide:

  * a custom `getCommand()` using SOQL or CLI
  * a `parseResult()` method to extract the fields you need

---

## 2. Update Metadata Model

📄 Edit `src/salesforce/data/model.ts`:

* **Add to `FileType`:**

  ```ts
  <NewMetadataType>: ".<file-extension>-meta.xml",
  ```

* **Add to `MetadataLabels`:**

  ```ts
  [FileType.<NewMetadataType>]: "<Label>",
  ```

* **If deployable**, add to `DeployableMetadataKeys`:

  ```ts
  <NewMetadataType>: FileType.<NewMetadataType>,
  ```

* **Add a typed interface:**

  ```ts
  export interface <NewMetadataType> extends MetadataRecord {
    // Optional: Label, Description, IsCustom, etc.
  }
  ```

---

## 3. Register the Metadata in the Extension

### `src/extension.ts`

```ts
import { <newmetadata> } from "./openers";
...
{ name: "<NewMetadataType>", handlers: <newmetadata>.registerHandlers(context) },
```

### `src/openers/index.ts`

```ts
export * as <newmetadata> from "./<newmetadata>/helpers";
```

---

## 4. Add Path Resolver

### `src/utils/path.ts`

```ts
import * as <newmetadata> from "../openers/<newmetadata>/helpers";
...
[FileType.<NewMetadataType>]: <newmetadata>.resolvePath,
```

---

## 5. Update Manifest Files

🛑 Do **not** edit `package.json` directly — only update files inside `scripts/manifest/`.

---

### 📄 `commands.json`

```json
{
  "command": "extension.open<NewMetadataType>InViewMode",
  "title": "SFDX: Open <Label> <View Mode>"
},
{
  "command": "extension.open<NewMetadataType>InEditMode",
  "title": "SFDX: Open <Label> <Edit Mode>"
},
{
  "command": "extension.openCurrent<NewMetadataType>InViewMode",
  "title": "SFDX: Open Current <Label> <View Mode>"
},
{
  "command": "extension.openCurrent<NewMetadataType>InEditMode",
  "title": "SFDX: Open Current <Label> <Edit Mode>"
}
```

---

### 📄 `menus.json`

**Explorer Context:**

```json
{
  "command": "extension.open<NewMetadataType>InEditMode",
  "when": "resourceFilename =~ /\\.<file-extension>-meta\\.xml$/",
  "group": "z_commands"
},
{
  "command": "extension.open<NewMetadataType>InViewMode",
  "when": "resourceFilename =~ /\\.<file-extension>-meta\\.xml$/",
  "group": "z_commands"
}
```

**Command Palette:**

```json
{
  "command": "extension.open<NewMetadataType>InEditMode",
  "when": "false"
},
{
  "command": "extension.open<NewMetadataType>InViewMode",
  "when": "false"
}
```

---

### 📄 `activationEvents.json`

```json
"onCommand:extension.open<NewMetadataType>InEditMode",
"onCommand:extension.open<NewMetadataType>InViewMode",
"onCommand:extension.openCurrent<NewMetadataType>InEditMode",
"onCommand:extension.openCurrent<NewMetadataType>InViewMode"
```

---

### 📄 `contributes.json`

If the new metadata type is deployable, update the following fields:

```json
"default": ["Flow", "Bot", "<NewMetadataType>"]
...
"enum": ["Flow", "Bot", ..., "<NewMetadataType>"]
...
"enumDescriptions": ["Flows", "Bots", ..., "<Label>s"]
```

---

## ✅ Final Notes

* 🛠 Use PascalCase for `<NewMetadataType>` and kebab/lowercase for `<newmetadata>` folder names.
* 🔁 Replace `<Label>`, `<file-extension>`, `<View Mode>`, and `<Edit Mode>` with accurate labels (e.g., "Summary", "Setup", "Builder").
* 📦 Use `package.base.json` and `scripts/manifest/` to manage manifest updates safely.
