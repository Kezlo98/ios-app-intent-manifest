# IAIM Specification

**Version:** 1.0
**Status:** Draft

## Overview

IAIM (iOS App Intent Manifest) is a minimal JSON-based specification for describing iOS App Intents in a machine-readable format. It enables AI agents and external tools to discover and understand app capabilities.

## Manifest Structure

```json
{
  "version": "1.0",
  "app": {
    "name": "string",
    "bundleId": "string"
  },
  "intents": []
}
```

## Fields

### Root Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `version` | string | Yes | Schema version (format: `X.Y`) |
| `app` | object | Yes | App metadata |
| `intents` | array | Yes | List of intent definitions |

### App Object

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Yes | Display name of the app |
| `bundleId` | string | Yes | iOS bundle identifier |

### Intent Object

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Yes | Human-readable intent identifier (must be unique within manifest) |
| `description` | string | Yes | What the intent does (AI-friendly) |
| `params` | array | No | Input parameters |
| `returns` | object | No | Return type description |
| `requiresConfirmation` | boolean | No | Requires user confirmation (default: false) |

**Note:** Intent names should be unique within a manifest to avoid ambiguity for AI agents.

### Parameter Object

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Yes | Parameter name |
| `type` | string | Yes | One of: `string`, `number`, `boolean`, `array`, `object` |
| `description` | string | No | Parameter description |
| `required` | boolean | No | Is parameter required (default: false) |

### Returns Object

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | string | No | One of: `string`, `number`, `boolean`, `array`, `object`, `null` |
| `description` | string | No | Return value description |

## Type System

IAIM uses 5 basic JSON types:

| Type | Description |
|------|-------------|
| `string` | Text values |
| `number` | Numeric values (int or float) |
| `boolean` | True/false values |
| `array` | Ordered collections |
| `object` | Key-value structures |

## Swift Type Mapping

| Swift/App Intent Type | IAIM Type | Notes |
|-----------------------|-----------|-------|
| `String` | `string` | Direct mapping |
| `Int`, `Double`, `Float` | `number` | Unified numeric |
| `Bool` | `boolean` | Direct mapping |
| `Array<T>` | `array` | Describe element type in description |
| `Entity<T>` | `object` | Describe entity in description |
| `FileEntity` | `object` | Describe expected file type |
| `URL` | `string` | Describe format in description |
| `Date` | `string` | ISO 8601 format assumed |
| `Void` | `null` or omit `returns` | No return value |

## Discovery

Manifests are discovered via URL scheme:

```
myapp://iaim-manifest
```

iOS apps should handle this URL and return the manifest JSON.

### Alternative: Universal Links

```
https://example.com/.well-known/iaim.json
```

## Example

```json
{
  "version": "1.0",
  "app": {
    "name": "Messages",
    "bundleId": "com.example.messages"
  },
  "intents": [
    {
      "name": "SendMessage",
      "description": "Send a text message to a contact",
      "params": [
        {
          "name": "recipient",
          "type": "string",
          "description": "Contact name or phone number",
          "required": true
        },
        {
          "name": "message",
          "type": "string",
          "description": "Message content to send",
          "required": true
        }
      ],
      "returns": {
        "type": "object",
        "description": "Confirmation with message ID"
      },
      "requiresConfirmation": true
    },
    {
      "name": "GetRecentMessages",
      "description": "Retrieve recent messages",
      "params": [
        {
          "name": "limit",
          "type": "number",
          "description": "Maximum number of messages to return",
          "required": false
        }
      ],
      "returns": {
        "type": "array",
        "description": "List of recent messages"
      },
      "requiresConfirmation": false
    }
  ]
}
```

## Known Limitations

1. **Entity Queries**: Dynamic entity resolution not captured in schema
2. **Parameter Dependencies**: Conditional params not modeled
3. **Return Shape**: Object structures not schema'd, only described
4. **Localization**: English descriptions only; AI translates at runtime
5. **Discovery Bootstrapping**: Requires prior knowledge of app's URL scheme

## Validation

Validate manifests against the official JSON Schema:

```bash
# Using ajv-cli
npx ajv validate -s schemas/manifest.json -d your-manifest.json

# Using python-jsonschema
python -m jsonschema -i your-manifest.json schemas/manifest.json
```

## Versioning

- Schema uses `MAJOR.MINOR` versioning
- Breaking changes increment MAJOR
- Additions increment MINOR
- Current version: `1.0`
