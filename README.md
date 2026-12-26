# saba2gou-jsonui

Minecraft Bedrock Edition（統合版）の JSON UI 用 JSON Schema です。

## 機能

- プロパティの入力補完
- 要素の種類に応じた補完候補の表示
- 日本語によるプロパティの説明
- 構文やプロパティのエラーチェック
- コードスニペット

## スキーマ URL

https://saba2gou-jsonui.pages.dev/jsonui.schema.json

## 導入方法

### 1. VS Code の設定

`settings.json` に以下の設定を追加してください。

```json
{
  "json.schemaDownload.trustedDomains": {
    "https://saba2gou-jsonui.pages.dev/jsonui.schema.json": true
  }
}
```

VS Code 上でスキーマの信頼を求められた場合は、**Trust URI** を選択することでも許可できます。

### 2. スキーマの適用

JSON UI ファイルのルートに `$schema` を追加してください。

```json
{
  "$schema": "https://saba2gou-jsonui.pages.dev/jsonui.schema.json",
  "namespace": "example"
}
```

## 使用例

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
