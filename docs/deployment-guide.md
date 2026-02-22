# IAIM Deployment Guide

**Last Updated:** 2026-02-21
**Version:** 1.0
**Status:** Phase 1 Complete

## Overview

This guide covers deployment strategies for IAIM manifests in iOS applications, including configuration, validation, and best practices for production environments.

## Deployment Strategies

### Strategy 1: URL Scheme Discovery

**Best for:** Development, testing, internal apps

**Implementation:**

```swift
// In AppDelegate or App struct
func application(_ app: UIApplication,
                 open url: URL,
                 options: [UIApplication.OpenURLOptionsKey : Any] = [:]) -> Bool {
    if url.scheme == "myapp" && url.host == "iaim-manifest" {
        handleManifestRequest()
        return true
    }
    return false
}

func handleManifestRequest() {
    let manifest = generateIAIMManifest()
    // Return JSON response
}
```

**Info.plist Configuration:**
```xml
<key>CFBundleURLTypes</key>
<array>
    <dict>
        <key>CFBundleURLSchemes</key>
        <array>
            <string>myapp</string>
        </array>
    </dict>
</array>
```

### Strategy 2: Universal Links

**Best for:** Production apps, public discovery

**Implementation:**

1. **Create manifest file at:**
```
https://example.com/.well-known/iaim.json
```

2. **Configure Associated Domains:**
```xml
<!-- Entitlements file -->
<key>com.apple.developer.associated-domains</key>
<array>
    <string>applinks:example.com</string>
</array>
```

3. **Create apple-app-site-association file:**
```json
{
  "applinks": {
    "apps": [],
    "details": [
      {
        "appID": "TEAMID.com.example.myapp",
        "paths": ["/.well-known/iaim.json"]
      }
    ]
  }
}
```

## Manifest Generation

### Option 1: Static Manifest

**Best for:** Apps with stable intent definitions

**Implementation:**

```swift
// Create static manifest file
// Assets/iaim-manifest.json

import Foundation

func loadStaticManifest() -> Data {
    guard let url = Bundle.main.url(forResource: "iaim-manifest", withExtension: "json"),
          let data = try? Data(contentsOf: url) else {
        return Data()
    }
    return data
}
```

### Option 2: Dynamic Generation

**Best for:** Apps with dynamic intent availability

**Implementation:**

```swift
import Foundation
import AppIntents

struct IAIMGenerator {
    static func generateManifest() -> [String: Any] {
        return [
            "version": "1.0",
            "app": [
                "name": Bundle.main.appName,
                "bundleId": Bundle.main.bundleIdentifier ?? ""
            ],
            "intents": generateIntentDefinitions()
        ]
    }

    static func generateIntentDefinitions() -> [[String: Any]] {
        // Iterate over app intents and generate definitions
        // This is a manual process in Phase 1
        return [
            [
                "name": "SendMessage",
                "description": "Send a text message to a contact",
                "params": [
                    [
                        "name": "recipient",
                        "type": "string",
                        "description": "Contact name or phone number",
                        "required": true
                    ],
                    [
                        "name": "message",
                        "type": "string",
                        "description": "Message content to send",
                        "required": true
                    ]
                ],
                "returns": [
                    "type": "object",
                    "description": "Confirmation with message ID"
                ],
                "requiresConfirmation": true
            ]
        ]
    }
}

extension Bundle {
    var appName: String {
        return object(forInfoDictionaryKey: "CFBundleDisplayName") as? String
            ?? object(forInfoDictionaryKey: "CFBundleName") as? String
            ?? "Unknown App"
    }
}
```

## Validation

### Pre-Deployment Validation

**Using ajv-cli:**
```bash
# Install ajv-cli
npm install -g ajv-cli

# Validate your manifest
npx ajv validate \
  -s /path/to/schemas/manifest.json \
  -d /path/to/your/manifest.json
```

**Using python-jsonschema:**
```bash
# Install jsonschema
pip install jsonschema

# Validate your manifest
python -m jsonschema \
  -i /path/to/your/manifest.json \
  /path/to/schemas/manifest.json
```

### Runtime Validation

**Add validation before serving:**

```swift
import Foundation

func validateManifest(_ data: Data) -> Bool {
    guard let json = try? JSONSerialization.jsonObject(with: data) as? [String: Any],
          let version = json["version"] as? String,
          let app = json["app"] as? [String: Any],
          let intents = json["intents"] as? [[String: Any]] else {
        return false
    }

    // Validate structure
    guard !app["name"].isNil,
          !app["bundleId"].isNil,
          !intents.isEmpty else {
        return false
    }

    // Validate each intent
    for intent in intents {
        guard let name = intent["name"] as? String,
              let description = intent["description"] as? String,
              !name.isEmpty,
              !description.isEmpty else {
            return false
        }
    }

    return true
}
```

## Deployment Checklist

### Pre-Deployment

- [ ] Manifest validates against schema
- [ ] All intents documented with descriptions
- [ ] Parameters have type and description
- [ ] Return values documented where applicable
- [ ] Sensitive intents marked with `requiresConfirmation`
- [ ] URL scheme configured in Info.plist
- [ ] Universal Links configured (if applicable)
- [ ] HTTPS enabled for Universal Links

### Deployment

- [ ] Test manifest discovery on device
- [ ] Test with multiple AI agents
- [ ] Verify manifest accessibility
- [ ] Check for proper Content-Type headers
- [ ] Test manifest updates

### Post-Deployment

- [ ] Monitor manifest access logs
- [ ] Track validation errors
- [ ] Update documentation as needed
- [ ] Plan for schema version updates

## Environment Configuration

### Development

```swift
#if DEBUG
let manifestURL = "myapp-dev://iaim-manifest"
#else
let manifestURL = "myapp://iaim-manifest"
#endif
```

### Production

```swift
let manifestBaseURL = "https://example.com"
let manifestPath = "/.well-known/iaim.json"
let manifestURL = "\(manifestBaseURL)\(manifestPath)"
```

## Caching Strategy

### Client-Side Caching (AI Agent)

```typescript
interface ManifestCache {
  get(appURL: string): Manifest | null;
  set(appURL: string, manifest: Manifest, ttl: number): void;
  invalidate(appURL: string): void;
}
```

**Recommended TTL:**
- Development: 5 minutes
- Production: 1 hour
- Manual refresh: Always available

### Server-Side Caching (iOS App)

```swift
class ManifestCache {
    private let cache = NSCache<NSString, NSData>()

    func getManifest() -> Data? {
        return cache.object(forKey: "iaim-manifest") as Data?
    }

    func setManifest(_ data: Data) {
        cache.setObject(data as NSData, forKey: "iaim-manifest")
    }
}
```

## Monitoring

### Metrics to Track

```swift
struct ManifestMetrics {
    var requestCount: Int = 0
    var validationErrors: Int = 0
    var averageResponseTime: TimeInterval = 0
    var lastAccessTime: Date?
}
```

### Logging

```swift
func logManifestAccess() {
    let timestamp = ISO8601DateFormatter().string(from: Date())
    print("[IAIM] Manifest accessed at \(timestamp)")
}

func logValidationError(_ error: Error) {
    print("[IAIM] Validation error: \(error.localizedDescription)")
}
```

## Security Considerations

### HTTPS Enforcement

```swift
func ensureHTTPS(url: URL) -> Bool {
    return url.scheme == "https"
}
```

### Rate Limiting

```swift
class RateLimiter {
    private var requests: [String: [Date]] = [:]
    private let maxRequests = 10
    private let window: TimeInterval = 60 // seconds

    func shouldAllow(client: String) -> Bool {
        let now = Date()
        var clientRequests = requests[client] ?? []

        // Remove old requests
        clientRequests = clientRequests.filter { now.timeIntervalSince($0) < window }

        if clientRequests.count < maxRequests {
            clientRequests.append(now)
            requests[client] = clientRequests
            return true
        }

        return false
    }
}
```

## Version Management

### Schema Versioning

```swift
let currentSchemaVersion = "1.0"

func checkVersionCompatibility(requestedVersion: String) -> Bool {
    // For now, only support 1.0
    return requestedVersion == currentSchemaVersion
}
```

### Manifest Versioning

```json
{
  "version": "1.0",
  "app": {
    "name": "My App",
    "bundleId": "com.example.myapp",
    "appVersion": "1.2.3"
  },
  "intents": []
}
```

## Troubleshooting

### Common Issues

**Issue: URL scheme not opening**
- Verify Info.plist configuration
- Check scheme spelling
- Test with Safari: `myapp://iaim-manifest`

**Issue: Universal Link not working**
- Verify apple-app-site-association file
- Check Associated Domains entitlement
- Ensure HTTPS is working
- Validate path configuration

**Issue: Schema validation failing**
- Validate manifest manually first
- Check JSON syntax
- Verify required fields
- Check enum values

**Issue: Manifest not updating**
- Clear cache on client
- Check server cache
- Verify file permissions

### Debug Mode

```swift
#if DEBUG
func debugManifest(_ manifest: [String: Any]) {
    if let json = try? JSONSerialization.data(withJSONObject: manifest, options: .prettyPrinted),
       let string = String(data: json, encoding: .utf8) {
        print("[IAIM] Generated manifest:\n\(string)")
    }
}
#endif
```

## Performance Optimization

### Manifest Size Optimization

```swift
func optimizeManifest(_ manifest: [String: Any]) -> [String: Any] {
    // Remove empty optional fields
    // Compress descriptions where possible
    // Use shorter field names (not recommended for readability)
    return manifest
}
```

### Response Compression

```swift
func compressManifest(_ data: Data) -> Data {
    return (try? data.gzipped()) ?? data
}
```

## Rollback Strategy

### Previous Version Access

```swift
func getManifest(version: String) -> Data? {
    switch version {
    case "1.0":
        return loadManifestV1()
    case "0.9":
        return loadManifestV0_9()
    default:
        return nil
    }
}
```

## References

- Specification: `/Users/nam/galaxy/sonbip/ios-agent-protocol/SPEC.md`
- Schema: `/Users/nam/galaxy/sonbip/ios-agent-protocol/schemas/manifest.json`
- System Architecture: `/Users/nam/galaxy/sonbip/ios-agent-protocol/docs/system-architecture.md`
