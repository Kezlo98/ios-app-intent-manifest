# IAIM System Architecture

**Last Updated:** 2026-02-21
**Version:** 1.0
**Status:** Phase 1 Complete

## Architecture Overview

IAIM enables AI agents to discover and interact with iOS app capabilities through a simple, JSON-based manifest system. The architecture follows a client-server pattern where iOS apps expose their capabilities via a standardized manifest.

## Core Components

```
┌─────────────────────────────────────────────────────────────────────┐
│                         IAIM Ecosystem                              │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌─────────────┐         ┌─────────────┐         ┌─────────────┐   │
│  │   AI Agent  │         │ Discovery   │         │  iOS App    │   │
│  │  (Consumer) │────────▶│   Layer     │◀────────│ (Provider)  │   │
│  │             │         │             │         │             │   │
│  └─────────────┘         └─────────────┘         └─────────────┘   │
│         │                       │                       │          │
│         │ 1. Discover           │ 2. Fetch              │ 3. Parse  │
│         │    Capabilities       │    Manifest           │    &      │
│         │                       │                       │  Validate │
│         ▼                       ▼                       ▼          │
│  ┌─────────────┐         ┌─────────────┐         ┌─────────────┐   │
│  │   Manifest  │         │   URL       │         │    Intent   │   │
│  │   Parser    │         │   Handler   │         │  Executor   │   │
│  └─────────────┘         └─────────────┘         └─────────────┘   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

## Component Details

### 1. AI Agent (Consumer)

**Responsibilities:**
- Discover app capabilities via manifest
- Parse and validate manifest JSON
- Select appropriate intents for user requests
- Construct intent invocations with parameters
- Handle intent responses

**Interfaces:**
- Input: User natural language request
- Output: Intent invocation
- Discovery: URL scheme or Universal Link

**Key Functions:**
```
discoverCapabilities(appURL: URL) -> Manifest
parseManifest(json: Data) -> Manifest
validateManifest(manifest: Manifest) -> Bool
findIntent(manifest: Manifest, request: String) -> Intent?
invokeIntent(intent: Intent, params: Params) -> Result
```

### 2. iOS App (Provider)

**Responsibilities:**
- Expose manifest via URL scheme or Universal Link
- Generate manifest from App Intent definitions
- Validate incoming intent invocations
- Execute intents with provided parameters
- Return results in structured format

**Interfaces:**
- Manifest Endpoint: `myapp://iaim-manifest`
- Intent Invocation: iOS App Intents framework
- Response: Type-safe return values

**Key Functions:**
```
handleManifestURL() -> Manifest
generateManifest() -> Manifest
registerIntentHandler(intent: Intent)
executeIntent(name: String, params: Params) -> Result
```

### 3. Discovery Layer

**Protocols:**

#### URL Scheme Discovery
```
Pattern: {scheme}://iaim-manifest
Example: myapp://iaim-manifest

Handler: UIApplicationDelegate.application(_:open:)
```

#### Universal Link Discovery
```
Pattern: https://{domain}/.well-known/iaim.json
Example: https://example.com/.well-known/iaim.json

Handler: Universal Links configuration
```

### 4. Manifest Schema

**Structure:**
```
Manifest
├── version: string (MAJOR.MINOR)
├── app: App
│   ├── name: string
│   └── bundleId: string
└── intents: Intent[]
    ├── name: string
    ├── description: string
    ├── params: Parameter[]
    │   ├── name: string
    │   ├── type: string
    │   ├── description: string
    │   └── required: boolean
    ├── returns: Return
    │   ├── type: string
    │   └── description: string
    └── requiresConfirmation: boolean
```

**Schema Definition:** `/Users/nam/galaxy/sonbip/ios-agent-protocol/schemas/manifest.json`

## Data Flow

### Discovery Flow

```
1. AI Agent → iOS App: Discovery Request
   URL: myapp://iaim-manifest

2. iOS App → AI Agent: Manifest JSON
   Content-Type: application/json
   Body: { version, app, intents }

3. AI Agent: Validate Manifest
   Tool: ajv-cli or python-jsonschema
   Schema: schemas/manifest.json

4. AI Agent: Cache Capabilities
   Store: Intent definitions for matching
```

### Intent Invocation Flow

```
1. User → AI Agent: Natural Language Request
   "Send a message to John saying hello"

2. AI Agent: Match Intent
   Input: User request
   Match: SendMessage intent
   Confidence: High

3. AI Agent: Extract Parameters
   recipient: "John"
   message: "hello"

4. AI Agent → iOS App: Intent Invocation
   Method: iOS App Intents framework
   Intent: SendMessage
   Parameters: { recipient: "John", message: "hello" }

5. iOS App: Execute Intent
   - Validate parameters
   - Request confirmation if required
   - Execute intent
   - Capture result

6. iOS App → AI Agent: Result
   Type: Object
   Content: { messageId: "12345", status: "sent" }

7. AI Agent → User: Response
   "Message sent successfully"
```

## Type System

### Type Mapping

| IAIM Type | JSON Schema | Swift/App Intent | Description |
|-----------|-------------|------------------|-------------|
| `string` | `"type": "string"` | `String`, `URL`, `Date` | Text values |
| `number` | `"type": "number"` | `Int`, `Double`, `Float` | Numeric values |
| `boolean` | `"type": "boolean"` | `Bool` | True/false |
| `array` | `"type": "array"` | `Array<T>` | Collections |
| `object` | `"type": "object"` | `Entity<T>`, `FileEntity` | Structured data |
| `null` | `"type": "null"` | `Void` | No return |

### Type Validation

```typescript
interface TypeValidator {
  validate(value: any, type: IAIMType): boolean;
  coerce(value: any, type: IAIMType): any;
}
```

## Security Architecture

### Threat Model

| Threat | Mitigation |
|--------|------------|
| Manifest tampering | HTTPS for Universal Links |
| Unauthorized intent execution | App-level auth |
| Parameter injection | Type validation |
| Information disclosure | No sensitive data in manifest |

### Security Layers

```
┌─────────────────────────────────────┐
│      Application Layer              │
│  - User authentication              │
│  - Permission checks                │
└─────────────────────────────────────┘
              ▲
┌─────────────────────────────────────┐
│      Intent Execution Layer         │
│  - Parameter validation             │
│  - Confirmation dialogs             │
└─────────────────────────────────────┘
              ▲
┌─────────────────────────────────────┐
│      Manifest Discovery Layer       │
│  - URL scheme validation            │
│  - HTTPS enforcement                │
└─────────────────────────────────────┘
```

## Extension Points

### Future: Custom Types
```json
{
  "name": "customTypes",
  "types": [
    {
      "name": "Color",
      "base": "string",
      "format": "hex"
    }
  ]
}
```

### Future: Parameter Dependencies
```json
{
  "name": "sendMessage",
  "params": [
    {
      "name": "method",
      "type": "string",
      "enum": ["email", "sms"]
    },
    {
      "name": "recipient",
      "type": "string",
      "dependsOn": "method",
      "constraints": {
        "email": "format: email",
        "sms": "format: phone"
      }
    }
  ]
}
```

### Future: Entity Queries
```json
{
  "name": "sendMoney",
  "params": [
    {
      "name": "recipient",
      "type": "object",
      "entityQuery": {
        "type": "Contact",
        "displayProperty": "name",
        "queryProperty": "accountId"
      }
    }
  ]
}
```

## Performance Considerations

### Manifest Size
- Target: < 50KB for typical apps
- Compression: gzip for HTTP delivery
- Caching: Agent-side cache with TTL

### Validation Performance
- Schema validation: < 10ms
- Type checking: O(n) where n = parameters

### Discovery Latency
- URL scheme: < 50ms (local)
- Universal Link: < 200ms (network)

## Deployment Architecture

### Development Environment
```
iOS Simulator/Test Device
└── App with IAIM manifest
    └── Debug mode: verbose logging
```

### Production Environment
```
App Store / TestFlight
└── App with IAIM manifest
    └── Production mode: minimal logging
    └── HTTPS for Universal Links
```

## Monitoring & Observability

### Metrics to Track
- Manifest fetch success rate
- Intent invocation success rate
- Parameter validation error rate
- Average discovery latency

### Logging Strategy
```
iOS App:
- Manifest requests received
- Intent invocations received
- Execution results

AI Agent:
- Manifest fetches
- Intent matches
- Parameter extraction results
```

## Compliance & Standards

### Standards Compliance
- JSON Schema Draft 2020-12
- iOS App Intents framework
- RFC 3986 (URI syntax)
- RFC 8259 (JSON)

### Platform Requirements
- iOS 14.0+ (App Intents introduction)
- Xcode 13.0+
- Swift 5.5+

## References

- Specification: `/Users/nam/galaxy/sonbip/ios-agent-protocol/SPEC.md`
- Schema: `/Users/nam/galaxy/sonbip/ios-agent-protocol/schemas/manifest.json`
- Code Standards: `/Users/nam/galaxy/sonbip/ios-agent-protocol/docs/code-standards.md`
