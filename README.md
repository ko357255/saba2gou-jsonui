# saba2gou-jsonui

JSON Schema for Minecraft Bedrock Edition JSON UI.

## Features

- Property autocompletion
- Type-specific suggestions
- Inline documentation in Japanese
- Syntax and property validation
- Code snippets

## Schema URL

https://saba2gou-jsonui.pages.dev/jsonui.schema.json

## Usage

### 1. Configure VS Code

Add the following to your `settings.json` to allow VS Code to download the schema.

```json
{
  "json.schemaDownload.trustedDomains": {
    "https://saba2gou-jsonui.pages.dev/jsonui.schema.json": true
  }
}
```

Alternatively, select **Trust URI** when prompted by VS Code.

### 2. Apply the schema

Add the `$schema` property to the root of your JSON UI file.

```json
{
  "$schema": "https://saba2gou-jsonui.pages.dev/jsonui.schema.json",
  "namespace": "example"
}
```

## Example

```json
{
  "$schema": "https://saba2gou-jsonui.pages.dev/jsonui.schema.json",
  "namespace": "example",

  "main_panel": {
    "type": "panel",
    "size": [200, 100],
    "controls": [
      {
        "title": {
          "type": "label",
          "text": "Hello World",
          "font_type": "smooth",
          "color": [1, 1, 1]
        }
      }
    ]
  }
}
```
