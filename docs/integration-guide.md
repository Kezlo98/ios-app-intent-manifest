# IAIM Integration Guide

## Overview

IAIM (iOS App Intent Manifest) is a JSON specification for describing your app's App Intents in a machine-readable format for AI agents.

## Quick Start

1. Create `iaim.json` manifest
2. Validate against schema
3. Bundle and expose via URL scheme

## Adding the Manifest

### Create the Manifest

```json
{
  "version": "1.0",
  "app": {
    "name": "MyApp",
    "bundleId": "com.company.myapp"
  },
  "intents": [
    {
      "name": "DoSomething",
      "description": "What this intent does for AI understanding",
      "params": [{ "name": "input", "type": "string", "required": true }],
      "returns": { "type": "object" }
    }
  ]
}
```

### Validate

```bash
python -m jsonschema -i iaim.json schemas/manifest.json
```

### Bundle

Add `iaim.json` to your Xcode project's resources.

## URL Scheme Setup

### Register in Info.plist

```xml
<key>CFBundleURLTypes</key>
<array>
    <dict>
        <key>CFBundleURLSchemes</key>
        <array><string>myapp</string></array>
    </dict>
</array>
```

### Handle Request

```swift
func application(_ app: UIApplication, open url: URL, options: [UIApplication.OpenURLOptionsKey: Any] = [:]) -> Bool {
    if url.host == "iaim-manifest" {
        if let json = getIAIMManifest() {
            // Return to calling app via universal link or share sheet
            // Implementation depends on your app's architecture
            print("IAIM Manifest: \(json)")
            return true
        }
    }
    return false
}

private func getIAIMManifest() -> String? {
    guard let url = Bundle.main.url(forResource: "iaim", withExtension: "json"),
          let data = try? Data(contentsOf: url),
          let json = String(data: data, encoding: .utf8) else { return nil }
    return json
}
```

### Alternative: Universal Links

Host at `https://yourdomain.com/.well-known/iaim.json`

## Best Practices

- **Keep in sync**: Update manifest when App Intents change
- **Naming**: Use PascalCase matching Swift struct names
- **Descriptions**: Write for AI - "Send a message to a contact" not "Does the thing"

## Validation

```bash
# Python
python -m jsonschema -i your-manifest.json schemas/manifest.json

# Online
# jsonschemavalidator.net
```

## Troubleshooting

| Issue | Fix |
|-------|-----|
| Validation fails | Check version format (`1.0`), required fields |
| URL scheme not working | Verify `CFBundleURLSchemes`, test in Safari |
| Manifest not found | Check "Copy Bundle Resources" in Xcode |

## Examples

- [messaging.json](../examples/messaging.json)
- [notes.json](../examples/notes.json)
- [media.json](../examples/media.json)

## Reference

- [SPEC.md](../SPEC.md) - Full specification
- [schemas/manifest.json](../schemas/manifest.json) - JSON Schema
