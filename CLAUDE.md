# MOVE Protocol Project

**Repository:** https://github.com/Splurfa/move-protocol

## What This Is

MOVE Protocol is a **generative coordination layer** that converts operator intent into builder-ready documentation through four primitives: **Map, Outcome, Verify, Exchange**.

> "If a project cannot answer the four MOVE questions explicitly, it is unsafe to build."

## Where Are We Now

| Phase | Status | Output |
|-------|--------|--------|
| Phase 1 | ✅ Complete | Protocol v1.0 specification |
| Phase 2 | ✅ Complete | Implementation vehicles (skill, commands, agents) |
| Phase 3 | ⏳ Next | Validate via Don's intake tool |

## Quick Start

**Commands:**
- `/move [intent]` - Full MOVE cycle
- `/move-map`, `/move-outcome`, `/move-verify`, `/move-exchange` - Individual primitives
- `/move-generate [path]` - Generate package from primitives
- `/move-validate [path]` - Validate package

**Skill:** Say "use MOVE to..." to activate the Move skill

**Agents:** `move-operator` (extract intent) | `move-builder` (generate package)

## Navigation

| Need | Go To |
|------|-------|
| New to MOVE? | [Getting Started](docs/getting-started/first-move-package.md) |
| Complete primitives | `/move` command or [Guide](docs/guides/completing-primitives.md) |
| Understand concepts | [Concepts](docs/concepts/) |
| Protocol reference | [Spec](spec/MOVE-PROTOCOL-v1.0.md) |
| Full documentation | [Documentation Index](docs/README.md) |

## Key Files

| File | Purpose |
|------|---------|
| `spec/MOVE-PROTOCOL-v1.0.md` | Canonical protocol specification |
| `packages/don-intake/` | Proof-of-concept package |
| `templates/` | Reusable templates |
| `docs/` | Complete documentation |

## Four Primitives

| Primitive | Question | Constraint |
|-----------|----------|------------|
| **Map** | Where are we? Where are we going? | Current → Desired state |
| **Outcome** | What exists when done? | BINARY (yes/no only) |
| **Verify** | How prove it worked? | EVIDENCE required |
| **Exchange** | What value moves? | Both parties |

## The Core Problem

AI collapsed build costs ($50K → $500). Small operators can now afford custom tools but can't write PRDs. Builders can deliver fast but need specifications. **The interface didn't exist for work at this scale.**

MOVE is that interface.

## What MOVE Generates

From 4 primitives, MOVE produces:
- Component specifications with edge case tables
- Synthetic test data
- Unit/integration/performance tests
- Configuration schema
- Deployment checklist
- Cost analysis (build cost + operating cost + ROI)
- Boundaries (in/out scope)
- Known ambiguities and assumptions
- Validation checklists

## Test Case: Don's Intake Tool

**Scenario:** CPA firm owner needs automated intake meeting processing.

**Current State:** Secretary attends meetings, takes notes, sends emails, creates calendar events manually (~$30-50/meeting in labor).

**Desired State:** Owner records meetings, system extracts summary/assignee/check-in date, auto-sends emails, auto-creates calendar events.

**Validation Logic:** If tool works from MOVE-generated docs without significant clarification requests → Protocol validated.

See [`packages/don-intake/move-package.md`](packages/don-intake/move-package.md) for complete example (~1,100 lines generated from 4 primitives).

## Lineage: SMALL Protocol

MOVE inherits from SMALL Protocol (smallprotocol.dev) by Justyn Clark.

**What MOVE Adopts from SMALL:**
1. Minimal primitives philosophy (resist expansion)
2. Immutability and append-only lineage (versioned packages)
3. Failure-aware design (rollback procedures)
4. File-based portability (no servers required)

**Where MOVE Diverges:**
1. Multi-party coordination (not single-agent execution)
2. Generative layer (produces docs, not executes contracts)
3. Human-readable priority (operators and builders are humans)

**Relationship:**
```
Operator → MOVE (generates) → Documentation Package → SMALL (governs agent execution)
```

## Next Steps

### For New Users
1. Read [Getting Started](docs/getting-started/first-move-package.md)
2. Review the [Don's intake tool example](packages/don-intake/move-package.md)
3. Try completing your own primitives with [the guide](docs/guides/completing-primitives.md)

### For Builders
1. Review [Protocol specification](spec/MOVE-PROTOCOL-v1.0.md)
2. Study [package structure templates](docs/reference/output-templates.md)
3. Understand [validation requirements](docs/guides/validating-packages.md)

### For Contributors
1. Read the [CONSTITUTION](docs/concepts/why-move-exists.md) to understand why MOVE exists
2. Review [Research Synthesis](research/RESEARCH-SYNTHESIS.md) for context
3. Check current phase status above

## Principles

| Principle | Source |
|-----------|--------|
| **Outcomes over activities** | JTBD, IEEE 830 verifiability |
| **Binary success conditions** | IEEE 830, outcomes-based contracting |
| **Evidence, not criteria** | Design-by-Contract, Given-When-Then |
| **Operator speaks operator** | Semantic gap research |
| **Make gaps explicit** | Gödel's theorem insight |
| **Dual validation** | Pact consumer-driven contracts |
| **Versioned, immutable packages** | SMALL Protocol lineage |
| **Proportional structure** | Lightweight contracting patterns |

## Success Criteria

Protocol is complete when:
1. ✅ Primitives defined as inputs (operator can answer 4 questions)
2. ✅ Outputs specified (document structure template exists)
3. ✅ Generative function works (MOVE produces complete docs from 4 answers)
4. ⏳ **Proven operational** (Don's tool built and works in production)

**Phase 3 validates the protocol.** Don's tool is the proof, not the product.
