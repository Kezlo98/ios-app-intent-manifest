# IAIM Codebase Summary

**Last Updated:** 2026-02-21
**Version:** 1.0
**Status:** Phase 1 Complete

**Generated from:** `/Users/nam/galaxy/sonbip/ios-agent-protocol/repomix-output.xml`

## Overview

IAIM (iOS App Intent Manifest) is a minimal JSON-based specification for describing iOS App Intents in a machine-readable format. This codebase contains the complete Phase 1 implementation including the core specification, JSON schema for validation, and comprehensive documentation.

**Repository Statistics:**
- **Total Files:** 15 files
- **Total Tokens:** 20,560 tokens
- **Total Characters:** 84,087 characters
- **Schema Lines:** 105 lines (manifest.json)
- **Primary Language:** Markdown (documentation), JSON (schema)

## Directory Structure

```
ios-agent-protocol/
├── SPEC.md                           # Core specification document (190 lines)
├── schemas/
│   └── manifest.json                 # IAIM manifest schema v1.0 (105 lines)
├── docs/
│   ├── project-overview-pdr.md       # Project overview & PDR
│   ├── code-standards.md             # Code standards & conventions
│   ├── codebase-summary.md           # This file
│   ├── design-guidelines.md          # Design guidelines
│   ├── deployment-guide.md           # Deployment guide
│   ├── system-architecture.md        # System architecture
│   └── project-roadmap.md            # Project roadmap
├── plans/
│   ├── 260221-1052-iaim-spec/        # IAIM specification planning
│   │   ├── plan.md
│   │   ├── phase-1-spec.md
│   │   ├── phase-2-examples.md
│   │   └── phase-3-docs.md
│   └── reports/                      # Execution reports
│       ├── brainstorm-260221-1052-iaim-specification.md
│       ├── code-reviewer-260221-1236-iaim-phase1.md
│       └── project-manager-260221-1240-iaim-phase1-complete.md
└── repomix-output.xml                # Codebase compaction
```

## File Analysis by Token Count

| File | Tokens | Chars | Percentage |
|------|--------|-------|------------|
| docs/deployment-guide.md | 2,503 | 10,609 | 12.2% |
| docs/project-roadmap.md | 2,385 | 10,147 | 11.6% |
| docs/system-architecture.md | 2,339 | 9,219 | 11.4% |
| docs/design-guidelines.md | 2,297 | 8,997 | 11.2% |
| docs/code-standards.md | 1,735 | 7,215 | 8.4% |
| SPEC.md | 1,528 | 5,107 | 7.4% |
| docs/project-overview-pdr.md | 1,391 | 5,759 | 6.8% |
| schemas/manifest.json | 825 | 3,464 | 4.0% |

## Core Components

### 1. Specification (SPEC.md)

**Purpose:** Canonical specification for IAIM v1.0

**Key Sections:**
- Overview and manifest structure
- Field definitions (root, app, intent, parameter, returns)
- Type system (5 basic types)
- Swift type mapping
- Discovery mechanisms (URL scheme, Universal Links)
- Example manifest
- Known limitations
- Validation instructions

**Highlights:**
- 190 lines of specification
- Complete field reference tables
- Working example manifest
- Validation commands for ajv-cli and python-jsonschema

### 2. JSON Schema (schemas/manifest.json)

**Purpose:** Machine-readable validation schema

**Schema Details:**
- **Standard:** JSON Schema Draft 2020-12
- **Schema ID:** `https://iaim.dev/schemas/1.0/manifest.json`
- **Size:** 105 lines
- **Structure:** Strict validation with `additionalProperties: false`

**Validation Features:**
- Version pattern matching (MAJOR.MINOR)
- Type constraints (enum: string, number, boolean, array, object)
- Required field enforcement
- Default value specifications
- Nested object validation

### 3. Documentation Suite

#### Project Overview & PDR (docs/project-overview-pdr.md)
- Executive summary and problem statement
- Functional requirements (FR1-FR3 complete)
- Non-functional requirements
- Phase status tracking
- Technical constraints and limitations
- Success metrics

#### Code Standards (docs/code-standards.md)
- Project structure conventions
- File naming standards
- JSON schema standards
- IAIM manifest conventions
- Intent and parameter naming
- Description writing guidelines
- Version control standards
- Testing standards

#### System Architecture (docs/system-architecture.md)
- Architecture overview diagram
- Component details (AI Agent, iOS App, Discovery Layer)
- Data flow (discovery and invocation)
- Type system architecture
- Security architecture
- Extension points
- Performance considerations

#### Design Guidelines (docs/design-guidelines.md)
- Design principles (minimalism, AI-native, schema as contract)
- Schema design guidelines
- Intent design guidelines
- Description writing templates
- Type usage guidelines
- Discovery design guidelines
- Error handling guidelines
- Extensibility guidelines

#### Deployment Guide (docs/deployment-guide.md)
- Deployment strategies (URL scheme, Universal Links)
- Manifest generation (static vs dynamic)
- Validation (pre-deployment, runtime)
- Deployment checklist
- Environment configuration
- Caching strategies
- Monitoring and logging
- Security considerations
- Troubleshooting guide

#### Project Roadmap (docs/project-roadmap.md)
- Phase status summary
- Phase 1 completion highlights
- Phase 2 planning (implementation examples)
- Phase 3 planning (documentation & tooling)
- Future considerations
- Timeline visualization
- Milestones and metrics
- Risk assessment

## Type System

### Basic Types
| IAIM Type | Description | Swift Equivalent |
|-----------|-------------|------------------|
| `string` | Text values | String, URL, Date |
| `number` | Numeric values | Int, Double, Float |
| `boolean` | True/false | Bool |
| `array` | Collections | Array<T> |
| `object` | Structured data | Entity<T>, FileEntity |
| `null` | No return | Void |

## Discovery Mechanisms

### URL Scheme
```
Pattern: {scheme}://iaim-manifest
Example: myapp://iaim-manifest
```

### Universal Links
```
Pattern: https://{domain}/.well-known/iaim.json
Example: https://example.com/.well-known/iaim.json
```

## Validation Tools

### Using ajv-cli
```bash
npx ajv validate -s schemas/manifest.json -d your-manifest.json
```

### Using python-jsonschema
```bash
python -m jsonschema -i your-manifest.json schemas/manifest.json
```

## Project Status

### Phase 1: ✅ Complete (2026-02-21)
- Core specification (SPEC.md)
- JSON Schema (schemas/manifest.json)
- Complete documentation suite
- Validation capability

### Phase 2: 🔄 Pending (Q2 2026)
- Swift code generator
- Sample iOS app
- Validation tools
- Test suite

### Phase 3: 📋 Planned (Q3 2026)
- Developer implementation guide
- AI agent integration guide
- Conformance test suite
- Registry service exploration

## Key Design Decisions

### Minimalism
- 5 basic types only
- Flat schema structure
- Optional fields over required
- 105-line schema

### AI-Native
- All descriptions written for AI consumption
- Explicit over implicit
- Context clues for disambiguation
- Side effects documented

### Schema as Contract
- JSON Schema Draft 2020-12
- Single source of truth
- Automated validation
- Specification matches schema exactly

## Known Limitations

1. **Entity Queries:** Dynamic entity resolution not captured
2. **Parameter Dependencies:** Conditional params not modeled
3. **Return Shape:** Object structures not schema'd
4. **Localization:** English only; AI translates at runtime
5. **Discovery Bootstrapping:** Requires prior knowledge of URL scheme

## Security Considerations

- Manifests are publicly accessible
- No sensitive data in manifests
- HTTPS for Universal Links
- `requiresConfirmation` for sensitive intents
- App-level authentication (not in manifest)

## Performance Targets

- Manifest size: < 50KB for typical apps
- Schema validation: < 10ms
- Discovery latency: < 50ms (URL scheme), < 200ms (Universal Link)

## References

- **Specification:** `/Users/nam/galaxy/sonbip/ios-agent-protocol/SPEC.md`
- **Schema:** `/Users/nam/galaxy/sonbip/ios-agent-protocol/schemas/manifest.json`
- **Planning:** `/Users/nam/galaxy/sonbip/ios-agent-protocol/plans/260221-1052-iaim-spec/`
- **Documentation:** `/Users/nam/galaxy/sonbip/ios-agent-protocol/docs/`

## Unresolved Questions

1. **Phase 2 Priorities:** Should Swift code generation or sample app implementation come first?
2. **Validation Tool Language:** What language for CLI validation tools (Rust, Go, Python)?
3. **Registry Service:** Should we explore a centralized registry for app manifest discovery?
4. **iOS Version Support:** Should samples support iOS 14+ or 15+ only?
5. **Community Platform:** What platforms to prioritize (Discord, Slack, GitHub Discussions)?

---

**Document Info:**
- Generated: 2026-02-21
- Based on: repomix-output.xml
- Total Files Analyzed: 15
- Total Tokens: 20,560
- Codebase Phase: 1 (Core Specification & Schema)
- Status: Complete
