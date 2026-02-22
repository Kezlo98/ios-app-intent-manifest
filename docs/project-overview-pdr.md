# IAIM Project Overview & PDR

**Last Updated:** 2026-02-21
**Version:** 1.0
**Status:** Phase 1 Complete

## Executive Summary

IAIM (iOS App Intent Manifest) is a minimal JSON-based specification for describing iOS App Intents in a machine-readable format. It enables AI agents and external tools to discover, understand, and interact with iOS app capabilities programmatically.

### Problem Statement

iOS App Intents provide a powerful way for apps to expose functionality to the system, Siri, and other apps. However, there is no standardized, machine-readable way for external systems (particularly AI agents) to:

1. Discover what intents an app supports
2. Understand the parameters and return types of each intent
3. Dynamically invoke intents without prior knowledge of the app

### Solution

IAIM defines a simple JSON schema that apps can expose via a URL scheme or HTTP endpoint, providing:
- Self-documenting API for app capabilities
- Standardized type system for parameters and returns
- AI-friendly descriptions for natural language understanding

## Product Development Requirements

### Functional Requirements

#### FR1: Core Schema Definition
- **Status**: ✅ Complete (Phase 1)
- **Description**: Define JSON schema for manifest structure
- **Acceptance Criteria**:
  - Schema validates against JSON Schema Draft 2020-12
  - Supports app metadata (name, bundleId)
  - Supports intent definitions with name, description, params, returns
  - Supports 5 basic types: string, number, boolean, array, object
  - Includes optional requiresConfirmation flag
- **Implementation**: `/Users/nam/galaxy/sonbip/ios-agent-protocol/schemas/manifest.json`

#### FR2: Discovery Mechanism
- **Status**: ✅ Complete (Phase 1)
- **Description**: Define standard way for agents to discover manifests
- **Acceptance Criteria**:
  - URL scheme pattern: `myapp://iaim-manifest`
  - Universal Link alternative: `https://example.com/.well-known/iaim.json`
  - Documented in specification
- **Implementation**: Section 5 of SPEC.md

#### FR3: Swift Type Mapping
- **Status**: ✅ Complete (Phase 1)
- **Description**: Document mapping from Swift/App Intent types to IAIM types
- **Acceptance Criteria**:
  - Covers all common Swift types
  - Covers common App Intent types (Entity, FileEntity, URL, Date)
  - Clear guidance on handling Void returns
- **Implementation**: Section 4 of SPEC.md

### Non-Functional Requirements

#### NFR1: Simplicity
- **Requirement**: Minimal schema, easy to implement
- **Status**: ✅ Met - Core schema is 105 lines
- **Metric**: Schema complexity < 150 lines

#### NFR2: AI-Friendly
- **Requirement**: Descriptions optimized for AI understanding
- **Status**: ✅ Met - All fields include AI-friendly descriptions
- **Metric**: All intent objects require description field

#### NFR3: Validation
- **Requirement**: Schema must be validated
- **Status**: ✅ Met - JSON Schema Draft 2020-12
- **Metric**: Passes ajv-cli and python-jsonschema validation

#### NFR4: Documentation
- **Requirement**: Complete specification document
- **Status**: ✅ Met - SPEC.md with examples
- **Metric**: All fields documented with examples

## Phase Status

### Phase 1: Core Specification & Schema ✅
**Status**: Complete
**Deliverables**:
- ✅ SPEC.md (core specification)
- ✅ schemas/manifest.json (JSON Schema)
- ✅ Type mapping documentation
- ✅ Discovery mechanism documentation
- ✅ Example manifest

### Phase 2: Implementation Examples (Pending)
**Planned Deliverables**:
- Swift code generator for manifest generation
- Sample iOS app with IAIM implementation
- Validation tools and tests

### Phase 3: Documentation & Tooling (Pending)
**Planned Deliverables**:
- Developer implementation guide
- AI agent integration guide
- CLI tools for manifest validation
- Conformance test suite

## Technical Constraints

### Dependencies
- iOS 14.0+ (for App Intents framework)
- JSON Schema Draft 2020-12 validators
- URL scheme handling or Universal Links

### Limitations
1. **Entity Queries**: Dynamic entity resolution not captured in schema
2. **Parameter Dependencies**: Conditional parameters not modeled
3. **Return Shape**: Object structures not schema'd, only described
4. **Localization**: English descriptions only; AI translates at runtime
5. **Discovery Bootstrapping**: Requires prior knowledge of app's URL scheme

## Success Metrics

### Adoption Metrics
- Number of apps implementing IAIM manifests
- Number of AI agents supporting IAIM discovery
- Community contributions to tools/examples

### Quality Metrics
- Schema validation pass rate: 100%
- Documentation completeness: 100%
- Example manifest accuracy: 100%

## Architecture Overview

```
┌─────────────────┐
│  AI Agent       │
│  (External)     │
└────────┬────────┘
         │ 1. Discover
         ▼
┌─────────────────┐
│  URL Scheme     │
│  myapp://iaim-  │
│  manifest       │
└────────┬────────┘
         │ 2. Fetch Manifest
         ▼
┌─────────────────┐
│  iOS App        │
│  (IAIM Provider)│
└────────┬────────┘
         │ 3. Parse & Validate
         ▼
┌─────────────────┐
│  JSON Schema    │
│  (manifest.json)│
└─────────────────┘
```

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2026-02-21 | Initial release - Phase 1 complete |

## Open Questions

1. **Phase 2 Scope**: Should we prioritize Swift code generation or sample app implementation first?
2. **Validation Tools**: What programming language for CLI validation tools (Rust, Go, Python)?
3. **Registry Service**: Should we explore a centralized registry for app manifest discovery?

## References

- Specification: `/Users/nam/galaxy/sonbip/ios-agent-protocol/SPEC.md`
- Schema: `/Users/nam/galaxy/sonbip/ios-agent-protocol/schemas/manifest.json`
- Project Planning: `/Users/nam/galaxy/sonbip/ios-agent-protocol/plans/260221-1052-iaim-spec/`
