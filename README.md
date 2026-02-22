# IAIM - iOS App Intent Manifest

A minimal JSON specification for making iOS App Intents machine-readable and AI-friendly.

## Quick Example

```json
{
  "version": "1.0",
  "app": {
    "name": "MyApp",
    "bundleId": "com.example.myapp"
  },
  "intents": [
    {
      "name": "SendMessage",
      "description": "Send a text message to a contact",
      "params": [
        { "name": "recipient", "type": "string", "required": true },
        { "name": "message", "type": "string", "required": true }
      ],
      "returns": { "type": "object", "description": "Message confirmation" },
      "requiresConfirmation": true
    }
  ]
}
```

## Why IAIM?

| For AI Agents | For Developers |
|---------------|----------------|
| Discover app capabilities | Document your App Intents |
| Understand action inputs/outputs | Generate documentation |
| Invoke intents correctly | Enable tool integration |

IAIM is like OpenAPI for iOS apps - a documentation layer that makes your app's capabilities discoverable.

## Getting Started

1. Read the [Integration Guide](docs/integration-guide.md)
2. See [examples/](examples/) for sample manifests
3. Validate against [schemas/manifest.json](schemas/manifest.json)

## Documentation

- [SPEC.md](SPEC.md) - Full specification
- [Integration Guide](docs/integration-guide.md) - How to add IAIM to your app
- [Examples](examples/) - Sample manifests for common app types

## Schema

Validate your manifest:

```bash
python -m jsonschema -i your-manifest.json schemas/manifest.json
```

## Contributing

1. Open an issue to discuss changes
2. Fork and submit a PR
3. Ensure examples validate against schema

## License

MIT
