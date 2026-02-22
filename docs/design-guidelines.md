# IAIM Design Guidelines

**Last Updated:** 2026-02-21
**Version:** 1.0
**Status:** Phase 1 Complete

## Design Principles

### 1. Minimalism First
IAIM prioritizes simplicity over comprehensive feature coverage.

**Rationale:**
- Reduces implementation burden
- Lowers barrier to adoption
- Easier to maintain and extend
- Faster validation and parsing

**Guidelines:**
- Start with 5 basic types only
- Avoid nested schemas
- Use flat structures where possible
- Default values over required fields

### 2. AI-Native Design
Every design decision considers AI agent consumption.

**Rationale:**
- Primary consumers are AI agents
- Natural language understanding is key
- Descriptive metadata is critical

**Guidelines:**
- All descriptions written for AI consumption
- Explicit over implicit (avoid ambiguity)
- Include context clues for disambiguation
- Document side effects and constraints

### 3. Schema as Contract
The JSON Schema is the single source of truth.

**Rationale:**
- Prevents drift between spec and implementation
- Enables automated validation
- Provides machine-readable definition

**Guidelines:**
- Schema MUST validate against itself
- Specification MUST match schema exactly
- Examples MUST pass schema validation
- Documentation MUST reference schema

### 4. Discoverability by Default
Design for easy discovery and understanding.

**Rationale:**
- AI agents need to discover capabilities dynamically
- No prior knowledge of app structure
- Self-documenting is critical

**Guidelines:**
- Standard discovery endpoints
- Clear naming conventions
- Comprehensive descriptions
- Examples for all major concepts

## Schema Design Guidelines

### Field Naming

#### DO:
```json
{
  "name": "SendMessage",
  "description": "Send a text message",
  "requiresConfirmation": true
}
```

#### DON'T:
```json
{
  "nm": "SendMessage",
  "desc": "Send a text message",
  "confirm": true
}
```

### Required vs Optional

#### DO:
```json
{
  "required": ["name", "description"],
  "properties": {
    "name": {...},
    "description": {...},
    "params": {...}  // Optional
  }
}
```

#### DON'T:
```json
{
  "required": ["name", "description", "params", "returns"]
  // Too many required fields
}
```

### Type Constraints

#### DO:
```json
{
  "type": "string",
  "enum": ["string", "number", "boolean", "array", "object"]
}
```

#### DON'T:
```json
{
  "type": "string"
  // No validation of allowed values
}
```

## Intent Design Guidelines

### Intent Naming

#### DO:
```
- SendMessage
- GetRecentMessages
- DeleteContact
- ShareFile
```

#### DON'T:
```
- msg  // Abbreviation
- sendMessage  // Inconsistent case
- send_message  // Snake case (not PascalCase)
- DoTheMessageThing  // Verbose, unclear
```

### Parameter Design

#### DO:
```json
{
  "name": "recipient",
  "type": "string",
  "description": "Contact name or phone number in E.164 format",
  "required": true
}
```

#### DON'T:
```json
{
  "name": "to",  // Unclear
  "type": "string",
  "description": "The recipient",  // Vague
  "required": true
}
```

### Return Value Design

#### DO:
```json
{
  "returns": {
    "type": "object",
    "description": "Confirmation with message ID and timestamp"
  }
}
```

#### DON'T:
```json
{
  "returns": {
    "type": "object"
    // No description - what's in the object?
  }
}
```

## Description Writing Guidelines

### Intent Descriptions

#### Template:
```
[Verb] [object] [context/precondition]. [Side effects if any].
```

#### Examples:

**Good:**
```
"Send a text message via iMessage or SMS to a contact. Requires user confirmation if the recipient is not in recent contacts."
```

**Bad:**
```
"Send message"  // Too brief
"Sends a textual communication to a recipient entity"  // Too verbose, not helpful
```

### Parameter Descriptions

#### Template:
```
[What it is] [format/constraints] [example if helpful].
```

#### Examples:

**Good:**
```
"Contact name from address book or phone number in E.164 format (e.g., +1234567890)"
"Maximum number of items to return, between 1 and 100"
```

**Bad:**
```
"The contact"  // Not helpful
"number"  // Just the type
"A limit"  // No constraints
```

### Return Value Descriptions

#### Template:
```
[What is returned] [structure details].
```

#### Examples:

**Good:**
```
"Confirmation object containing message ID, timestamp, and delivery status"
"Array of contact objects with name, phone number, and last contact date"
```

**Bad:**
```
"The result"  // Vague
"Data"  // Not helpful
```

## Type Usage Guidelines

### String Type

**When to use:**
- Text input
- Identifiers
- Formatted values (dates, URLs, phone numbers)

**Document format in description:**
```json
{
  "name": "phoneNumber",
  "type": "string",
  "description": "Phone number in E.164 format (e.g., +1234567890)"
}
```

### Number Type

**When to use:**
- All numeric values (integers and decimals)
- Counts, amounts, measurements

**Document range in description:**
```json
{
  "name": "quantity",
  "type": "number",
  "description": "Number of items, between 1 and 1000"
}
```

### Boolean Type

**When to use:**
- Flags
- Toggles
- Yes/no choices

**Be explicit about true vs false:**
```json
{
  "name": "includeDeleted",
  "type": "boolean",
  "description": "If true, include deleted items in results"
}
```

### Array Type

**When to use:**
- Ordered collections
- Multiple values of same type

**Document element type:**
```json
{
  "name": "tags",
  "type": "array",
  "description": "Array of tag strings for categorization"
}
```

### Object Type

**When to use:**
- Structured data
- Multiple related fields

**Document structure in description:**
```json
{
  "name": "address",
  "type": "object",
  "description": "Postal address with street, city, state, and ZIP code"
}
```

## Discovery Design Guidelines

### URL Scheme Design

**Pattern:**
```
{app-scheme}://iaim-manifest
```

**Examples:**
```
myapp://iaim-manifest
myapp://iaim-manifest?v=1.0  // Version specific
```

### Universal Link Design

**Pattern:**
```
https://{domain}/.well-known/iaim.json
```

**Examples:**
```
https://example.com/.well-known/iaim.json
https://api.example.com/v1/iaim.json  // Version specific
```

## Error Handling Guidelines

### Validation Errors

**Schema validation should be clear:**
```json
{
  "errors": [
    {
      "field": "intents[0].params[0].type",
      "message": "Must be one of: string, number, boolean, array, object",
      "value": "int"
    }
  ]
}
```

### Discovery Errors

**Return appropriate HTTP status:**
- `200 OK`: Valid manifest
- `404 Not Found`: No manifest available
- `500 Internal Server Error`: Generation failure

## Extensibility Guidelines

### Adding New Types (Future)

**Process:**
1. Propose use case
2. Define type semantics
3. Update schema with new version
4. Provide migration guide
5. Update examples

### Adding New Fields (Future)

**Process:**
1. Make fields optional by default
2. Provide fallback behavior
3. Document deprecation timeline
4. Update validation tools

## Compatibility Guidelines

### Version Management

**MAJOR version:** Breaking changes
- Remove required fields
- Change field types
- Change enum values

**MINOR version:** Additions only
- Add optional fields
- Add enum values
- Add new types

### Backwards Compatibility

**DO:**
```json
{
  "version": "1.0",  // Old format still supported
  "intents": [...]  // Existing structure
}
```

**DON'T:**
```json
{
  "version": "2.0",  // Breaking change
  "capabilityList": [...]  // Renamed from "intents"
}
```

## Testing Guidelines

### Schema Validation Tests

**Required test cases:**
- Valid minimal manifest
- Valid full manifest
- Missing required fields
- Invalid field types
- Invalid enum values

### Example Coverage

**Provide examples for:**
- Simple intent (no params)
- Intent with required params
- Intent with optional params
- Intent with return value
- Intent requiring confirmation
- Multiple intents

## Performance Guidelines

### Manifest Size

**Target:**
- Minimal manifest: < 1KB
- Typical app: < 10KB
- Complex app: < 50KB

**Optimization:**
- Avoid redundant descriptions
- Use concise but clear language
- Consider compression for HTTP delivery

### Validation Performance

**Target:**
- Schema validation: < 10ms
- Type checking: O(n) where n = parameters

## Security Guidelines

### Manifest Content

**DO:**
- Describe capabilities
- Document parameter formats
- Include permission hints

**DON'T:**
- Include sensitive data
- Expose implementation details
- Reveal authentication mechanisms

### Intent Execution

**DO:**
- Mark sensitive intents with `requiresConfirmation`
- Describe permission requirements
- Document side effects

**DON'T:**
- Bypass app-level authentication
- Auto-approve sensitive operations

## References

- Specification: `/Users/nam/galaxy/sonbip/ios-agent-protocol/SPEC.md`
- Schema: `/Users/nam/galaxy/sonbip/ios-agent-protocol/schemas/manifest.json`
- Code Standards: `/Users/nam/galaxy/sonbip/ios-agent-protocol/docs/code-standards.md`
