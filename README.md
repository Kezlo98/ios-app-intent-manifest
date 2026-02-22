# IAIM - iOS App Intent Manifest

A minimal JSON specification for making iOS App Intents machine-readable and AI-friendly.

## The Problem

iOS 16+ introduced **App Intents** - a powerful framework letting users control apps via Siri and Shortcuts. Developers define intents in Swift like:

```swift
struct SendMessageIntent: AppIntent {
    static var title: LocalizedStringResource = "Send Message"

    @Parameter(title: "Recipient")
    var recipient: String

    @Parameter(title: "Message")
    var message: String

    func perform() async throws -> some IntentResult {
        // Send the message...
        return .result()
    }
}
```

**But there's a gap:** This intent definition lives inside compiled Swift code. External tools, AI agents, and other apps have no way to discover what your app can do without reading your source code or documentation.

## The Solution

IAIM provides a **manifest file** - a JSON document that describes all your app's intents in a structured, machine-readable format. Think of it as **OpenAPI/Swagger for iOS apps**.

### How It Works

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  Your iOS App   │────▶│  IAIM Manifest   │────▶│   AI Agent /    │
│  (Swift Code)   │     │  (JSON File)     │     │   External Tool │
└─────────────────┘     └──────────────────┘     └─────────────────┘
        │                        │                        │
   Defines intents         Describes intents        Discovers &
   in Swift                in JSON                  invokes them
```

**Flow:**
1. **Developer** writes App Intents in Swift (existing iOS workflow)
2. **Developer** creates IAIM manifest describing those intents (new step)
3. **AI Agent** fetches the manifest via URL scheme or web
4. **AI Agent** understands app capabilities without seeing source code
5. **AI Agent** can invoke intents via Siri/Shortcuts with correct parameters

## Why IAIM?

| For AI Agents | For Developers |
|---------------|----------------|
| Discover app capabilities | Document your App Intents |
| Understand action inputs/outputs | Generate documentation |
| Invoke intents correctly | Enable tool integration |
| No source code access needed | Future-proof for AI era |

### Real-World Use Cases

**1. AI Assistants**
An AI assistant can read your messaging app's manifest and understand it can send messages, requiring a recipient and message body.

**2. Automation Tools**
Workflow tools can dynamically discover app capabilities and build integrations without manual configuration.

**3. App Discovery**
App stores or directories could index app capabilities, making apps searchable by what they *do*, not just keywords.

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

## Discovery Methods

IAIM manifests can be discovered in two ways:

### 1. URL Scheme (Recommended for apps)
```
myapp://iaim-manifest
```
Your app handles this URL and returns the manifest JSON.

### 2. Universal Links (Web-hosted)
```
https://example.com/.well-known/iaim.json
```
Host the manifest on your website for broader accessibility.

## Getting Started

1. Read the [Integration Guide](docs/integration-guide.md)
2. See [examples/](examples/) for sample manifests
3. Validate against [schemas/manifest.json](schemas/manifest.json)

## Documentation

- [SPEC.md](SPEC.md) - Full specification with all fields
- [Integration Guide](docs/integration-guide.md) - How to add IAIM to your app
- [Examples](examples/) - Sample manifests for common app types

## Schema Validation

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
