# 🛠 Guide: Adding New Metadata Type Support to Salesforce Metadata Opener

This guide explains how to add support for a new Salesforce metadata type to the VS Code extension.

---

## ✅ 1. Create Metadata Openers

In `src/openers/<newmetadata>/`, create two files:

### `helpers.ts`

- Define:

  - `registerHandlers()`
  - `open()`
  - `resolvePath()`

- Build edit/view mode Lightning URLs.

### `retriever.ts`

- Use `retrieve<T>()` from `salesforce/data/service.ts`
- Provide a custom `getCommand()` (SOQL or CLI) and `parseResult()`

---

## ✅ 2. Update Metadata Model

In `src/salesforce/data/model.ts`:

- Add to `FileType`:

  ```ts
  <NewMetadataType>: ".<file-extension>-meta.xml",
  ```

- Add to `MetadataLabels`:

  ```ts
  [FileType.<NewMetadataType>]: "<Label>",
  ```

- If deployable:

  ```ts
  <NewMetadataType>: FileType.<NewMetadataType>,
  ```

- Define metadata interface:

  ```ts
  export interface <NewMetadataType> extends MetadataRecord {
    // Optional fields like Label, Description, etc.
  }
  ```

---

## ✅ 3. Register Metadata in Extension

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

## ✅ 4. Add Path Resolver

### `src/utils/path.ts`

```ts
import * as <newmetadata> from "../openers/<newmetadata>/helpers";
...
[FileType.<NewMetadataType>]: <newmetadata>.resolvePath,
```

---

## ✅ 5. Update Manifest Files

Only modify files in `scripts/manifest/`. Never edit `package.json` directly.

### `commands.json`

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

### `menus.json`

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

### `activationEvents.json`

```json
"onCommand:extension.open<NewMetadataType>InEditMode",
"onCommand:extension.open<NewMetadataType>InViewMode",
"onCommand:extension.openCurrent<NewMetadataType>InEditMode",
"onCommand:extension.openCurrent<NewMetadataType>InViewMode"
```

### `contributes.json`

If deployable, update:

```json
"default": ["Flow", "Bot", "<NewMetadataType>"]
...
"enum": ["Flow", "Bot", ..., "<NewMetadataType>"]
...
"enumDescriptions": ["Flows", "Bots", ..., "<Label>s"]
```

---

> ✅ Do not modify `package.json` manually, only use `package.base.json` and manifest files.
