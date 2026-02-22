# IAIM Code Standards & Conventions

**Last Updated:** 2026-02-21
**Version:** 1.0
**Status:** Phase 1 Complete

## Project Structure

```
ios-agent-protocol/
├── SPEC.md                    # Core specification document
├── schemas/                   # JSON Schema definitions
│   └── manifest.json         # IAIM manifest schema (v1.0)
├── docs/                      # Project documentation
│   ├── project-overview-pdr.md
│   ├── code-standards.md
│   ├── codebase-summary.md
│   ├── design-guidelines.md
│   ├── deployment-guide.md
│   ├── system-architecture.md
│   └── project-roadmap.md
├── plans/                     # Project planning
│   └── reports/              # Execution reports
└── examples/                  # (Future) Example implementations
```

## File Naming Conventions

### Specification Files
- **Specification**: `SPEC.md` (top-level, canonical)
- **Schemas**: `schemas/{name}.json`
- **Schema ID Format**: `https://iaim.dev/schemas/{version}/{name}.json`

### Documentation Files
- Use kebab-case: `project-overview-pdr.md`
- Place in `/docs` directory
- Include version and last updated date in header

### Planning Files
- Plans: `plans/{date}-{slug}/`
- Reports: `plans/reports/{agent}-{date}-{slug}.md`
- Date format: `YYMMDD-HHMM` (e.g., `260221-1240`)

## JSON Schema Standards

### Schema Requirements
- Use JSON Schema Draft 2020-12
- Include `$schema` and `$id` fields
- Set `additionalProperties: false` for strict validation
- Include `description` for all fields
- Use `enum` for constrained string values
- Use `pattern` for format validation (e.g., version strings)

### Schema Structure Template
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://iaim.dev/schemas/{version}/{name}.json",
  "title": "{Title}",
  "description": "{Description}",
  "type": "object",
  "required": ["field1", "field2"],
  "properties": { },
  "additionalProperties": false
}
```

## IAIM Manifest Conventions

### Required Fields
Every IAIM manifest MUST include:
- `version`: Schema version (MAJOR.MINOR format)
- `app.name`: App display name
- `app.bundleId`: iOS bundle identifier
- `intents[]`: At least one intent definition

### Intent Naming
- Use PascalCase: `SendMessage`, `GetRecentMessages`
- Be descriptive but concise
- Avoid abbreviations unless widely understood
- Must be unique within manifest

### Parameter Naming
- Use camelCase: `recipient`, `messageContent`
- Use full words, not abbreviations
- Describe purpose in `description` field

### Description Writing
- Write for AI consumption
- Be explicit about what the intent/parameter does
- Include constraints or expected formats
- Examples:
  - Good: "Contact name or phone number in E.164 format"
  - Bad: "The recipient"

### Type Usage Guidelines
| Type | When to Use |
|------|-------------|
| `string` | Text, identifiers, formatted values |
| `number` | All numeric values (int or float) |
| `boolean` | True/false flags |
| `array` | Ordered collections (note element type in description) |
| `object` | Structured data (describe shape in description) |
| `null` | For `returns` when intent has no return value |

## Documentation Standards

### Specification Document (SPEC.md)
- Use clear section hierarchy
- Include tables for field definitions
- Provide examples for all major concepts
- Document limitations explicitly
- Include validation instructions

### Documentation File Template
```markdown
# {Title}

**Last Updated:** YYYY-MM-DD
**Version:** X.Y
**Status**: {Status}

## Overview
{Brief description}

## Sections
{Content}

## References
- Related files with absolute paths
```

## Code Review Checklist

### Schema Review
- [ ] Follows JSON Schema Draft 2020-12
- [ ] All fields have descriptions
- [ ] `additionalProperties: false` where appropriate
- [ ] `required` fields are minimal but correct
- [ ] `enum` values are exhaustive
- [ ] `pattern` regex is correct
- [ ] Schema validates with ajv-cli
- [ ] Schema validates with python-jsonschema

### Specification Review
- [ ] All fields documented
- [ ] Examples provided and accurate
- [ ] Limitations documented
- [ ] Type mapping complete
- [ ] Discovery mechanism clear
- [ ] Validation instructions included

### Documentation Review
- [ ] Files in correct locations
- [ ] Naming conventions followed
- [ ] Version numbers consistent
- [ ] Last updated dates current
- [ ] Cross-references accurate
- [ ] No unresolved TODOs (or documented)

## Version Control Standards

### Commit Messages
Use conventional commits:
- `feat:` New feature
- `docs:` Documentation changes
- `fix:` Bug fix
- `refactor:` Code restructuring
- `test:` Test additions/changes

Example:
```
feat(spec): add IAIM manifest schema v1.0

- Define core schema structure
- Add type system documentation
- Include discovery mechanism
```

### Branch Strategy
- `main`: Stable, released versions
- `develop`: Active development
- `feature/*`: Feature branches
- `docs/*`: Documentation updates

## Testing Standards

### Schema Validation
All schemas MUST be validated using:
```bash
# ajv-cli
npx ajv validate -s schemas/manifest.json -d examples/valid.json

# python-jsonschema
python -m jsonschema -i examples/valid.json schemas/manifest.json
```

### Example Coverage
- Provide at least one valid example
- Provide examples for edge cases
- Document expected validation errors

## AI Integration Guidelines

### Description Writing for AI
- Use complete sentences
- Be explicit about constraints
- Describe expected formats
- Mention side effects (confirmation, permissions)
- Include context clues for disambiguation

### Example
```json
{
  "name": "SendMessage",
  "description": "Send a text message via iMessage or SMS to a contact. Requires user confirmation if the recipient is not in recent contacts.",
  "params": [
    {
      "name": "recipient",
      "type": "string",
      "description": "Contact name from address book or phone number in E.164 format (e.g., +1234567890)",
      "required": true
    }
  ],
  "requiresConfirmation": true
}
```

## Quality Metrics

### Schema Quality
- Line count: Keep minimal (target < 150 lines for v1.0)
- Validation speed: Should validate in < 10ms
- Error messages: Clear, actionable

### Documentation Quality
- Completeness: All fields documented
- Accuracy: Examples match schema
- Clarity: No ambiguous language

## Security Considerations

### Manifest Exposure
- Manifests SHOULD be publicly accessible
- No sensitive data in manifests
- Use HTTPS for Universal Links
- Rate limiting recommended for public endpoints

### Intent Execution
- `requiresConfirmation` for sensitive operations
- No authentication in manifest (use app-level auth)
- Describe permission requirements in intent description

## Future Considerations

### Phase 2 Planning
- Swift code generation standards
- Example app conventions
- Validation tool specifications

### Phase 3 Planning
- CLI tool standards
- Conformance test suite structure
- Registry service API design

## References

- JSON Schema: https://json-schema.org/
- App Intents: https://developer.apple.com/documentation/appintents
- Project Overview: `/Users/nam/galaxy/sonbip/ios-agent-protocol/docs/project-overview-pdr.md`
