# MOVE Protocol Documentation

Complete documentation for the MOVE Protocol - a generative coordination layer between operator intent and builder execution.

## Documentation Structure

This documentation follows the [Diátaxis framework](https://diataxis.fr/):
- **Tutorials** teach by doing
- **How-to guides** solve specific problems
- **Concepts** explain and clarify
- **Reference** provides technical details

## Quick Navigation

### New to MOVE?

Start here to understand what MOVE is and create your first package:

1. [Why MOVE Exists](concepts/why-move-exists.md) - First principles and problem statement
2. [Your First MOVE Package](getting-started/first-move-package.md) - Step-by-step tutorial
3. [Four Primitives Explained](concepts/four-primitives.md) - Core concepts

### Ready to Use MOVE?

Practical guides for completing primitives and validating packages:

- [Completing Primitives](guides/completing-primitives.md) - How to answer the four questions
- [Validating Packages](guides/validating-packages.md) - Quality assurance and sign-off

### Looking for Details?

Technical reference for schemas and templates:

- [Primitive Schemas](reference/primitive-schemas.md) - YAML schema reference
- [Output Templates](reference/output-templates.md) - Package structure reference
- [Protocol Specification](../spec/MOVE-PROTOCOL-v1.0.md) - Complete canonical spec

## What is MOVE?

MOVE Protocol converts operator intent into builder-ready documentation through four primitives:

| Primitive | Question | Output |
|-----------|----------|--------|
| **Map** | Where are we? Where going? | Current state → Desired state |
| **Outcome** | What exists when done? | Binary success conditions |
| **Verify** | How prove it worked? | Evidence-based criteria |
| **Exchange** | What value moves? | Value for both parties |

From these four inputs, MOVE generates:
- Component specifications
- Test cases and synthetic data
- Configuration schemas
- Deployment checklists
- Cost analysis
- Boundaries and scope control

## Key Concepts

### The Problem MOVE Solves

AI collapsed build costs from $50K to $500. Small operators can now afford custom tools but can't write PRDs. Builders can deliver fast but need specifications.

**MOVE is the interface that didn't exist for work at this scale.**

### The MOVE Flow

```
Define → Generate → Work → Compare → Learn → Next
```

1. **Define** - Operator answers four primitives
2. **Generate** - MOVE creates builder-ready package
3. **Work** - Builder implements specifications
4. **Compare** - Both verify outcomes against evidence
5. **Learn** - Extract insights from execution
6. **Next** - Decide next MOVE or close

### Validation Philosophy

MOVE uses multi-layer validation:

- **Design-Time** - Are primitives complete and coherent?
- **Build-Time** - Does package match primitives?
- **Execution-Time** - Do outcomes match evidence?
- **Consumer-Driven** - Both parties sign off

Work does NOT begin until both operator and builder validate the package.

## Example: Don's Intake Tool

The project includes a complete worked example:

- **Package**: [packages/don-intake/move-package.md](../packages/don-intake/move-package.md)
- **For Buyer**: [packages/don-intake/for-don.md](../packages/don-intake/for-don.md)

This real-world case study shows:
- How an operator answers the four primitives
- What MOVE generates from those inputs
- Complete specifications for 6 components
- 30+ test cases
- Cost analysis and ROI calculation

**Result:** ~1,100 lines of documentation from ~100 lines of operator input.

## Documentation Index

### Getting Started (Tutorials)

| Document | Purpose | Audience |
|----------|---------|----------|
| [First MOVE Package](getting-started/first-move-package.md) | Create your first package step-by-step | New operators |

### Guides (How-To)

| Document | Purpose | Audience |
|----------|---------|----------|
| [Completing Primitives](guides/completing-primitives.md) | Answer the four questions effectively | Operators |
| [Validating Packages](guides/validating-packages.md) | Quality check and sign-off process | Both parties |

### Concepts (Explanation)

| Document | Purpose | Audience |
|----------|---------|----------|
| [Why MOVE Exists](concepts/why-move-exists.md) | First principles and problem context | Everyone |
| [Four Primitives](concepts/four-primitives.md) | Deep dive into Map, Outcome, Verify, Exchange | Operators |

### Reference (Technical Details)

| Document | Purpose | Audience |
|----------|---------|----------|
| [Primitive Schemas](reference/primitive-schemas.md) | YAML schema definitions | Builders, tooling |
| [Output Templates](reference/output-templates.md) | Package structure reference | Builders |
| [Protocol Spec](../spec/MOVE-PROTOCOL-v1.0.md) | Complete canonical specification | All |

## Principles

MOVE operates on these principles:

- **Outcomes over activities** - What exists, not what you do
- **Binary success conditions** - Yes/no, not "mostly works"
- **Evidence, not criteria** - Tangible proof required
- **Operator speaks operator** - No technical jargon required
- **Make gaps explicit** - Ambiguity is documented, not hidden
- **Dual validation** - Both parties must approve
- **Versioned packages** - Immutable, append-only lineage
- **Proportional structure** - Overhead scales with project size

## Contributing

MOVE is being defined through application. Phase 3 will validate the protocol via Don's intake tool.

See the [main README](../CLAUDE.md) for project status and contribution guidelines.

## Lineage

MOVE inherits from:
- **SMALL Protocol** - Minimal primitives philosophy
- **API Contract Patterns** - Multi-layer validation
- **Requirements Standards** - IEEE 830, INVEST, JTBD
- **Design-by-Contract** - Evidence-based verification

## Questions?

- Check the [Protocol Specification](../spec/MOVE-PROTOCOL-v1.0.md) for complete technical details
- Review [Research Synthesis](../RESEARCH-SYNTHESIS.md) for background context
- See worked example in [packages/don-intake/](../packages/don-intake/)
