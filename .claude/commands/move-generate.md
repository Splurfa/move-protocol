# MOVE Generate: Generate Package from Primitives

Generate a complete MOVE package from primitives at: **$PRIMITIVES_PATH**

## Purpose

Transform the four completed primitives (Map, Outcome, Verify, Exchange) into a complete 7-part builder-ready package using MOVE's generation rules.

## Instructions

### Step 1: Read the Specification

Reference `spec/MOVE-PROTOCOL-v1.0.md` for:
- Part 2: The Generative Function
- Part 3: The 7-Part Output Structure
- Part 6: Output Templates

### Step 2: Load the Primitives

Read the completed primitives from:
```
$PRIMITIVES_PATH/primitives.yaml
```

Verify all four primitives are present and complete:
- [ ] Map (current_state, desired_state, gap, context)
- [ ] Outcome (conditions[], completion_rule)
- [ ] Verify (test_scenario, success_criteria, failure_criteria, hard_constraints)
- [ ] Exchange (parties[], completion, disputes)

If any primitive is incomplete, stop and request completion.

### Step 3: Generate Part 1 - Contract

Format the primitives as an agreement document:

```markdown
## Part 1: Contract

### Map
**Current State:**
[From primitives.map.current_state]

**Desired State:**
[From primitives.map.desired_state]

**Gap:**
[From primitives.map.gap]

**Context:**
[From primitives.map.context]

### Outcome
| ID | Condition | Binary Test | Evidence |
|----|-----------|-------------|----------|
[From primitives.outcome.conditions[]]

**Completion Rule:** [primitives.outcome.completion_rule]

### Verify
[From primitives.verify - test_scenario, success_criteria, failure_criteria]

### Exchange
[From primitives.exchange - parties, completion, disputes]
```

### Step 4: Generate Part 2 - Specifications

Apply **Rule 1: Outcome → Specifications**

For each Outcome condition, generate a component specification:

```markdown
### S[N]: [Component Name derived from condition]

**Purpose:** [From Outcome condition]

**Must do:**
[Derive from Outcome binary_test - what behaviors are required]

**Inputs:**
[Analyze from Map and Outcome - what data triggers this component]

**Outputs:**
[Analyze from Outcome evidence - what this component produces]

**States:**
[Generate state machine for this component]
1. Idle → Active (trigger)
2. Active → Processing (action)
3. Processing → Complete (success)
4. Processing → Error (failure)

**Edge Cases:**
[Generate from context and constraints]
```

Generate one specification per Outcome condition.

### Step 5: Generate Part 3 - Testing

Apply **Rule 2: Outcome → Test Cases**

For each Outcome condition, generate test cases:

```markdown
### Synthetic Test Data
[Generate test data that allows builder to test without production access]
[Based on Verify test_scenario inputs]

### Unit Tests
| Test ID | Description | Setup | Input | Expected Result |
|---------|-------------|-------|-------|-----------------|
| T[N] | [From Outcome condition] | [From Verify preconditions] | [From Verify inputs] | [From Outcome binary_test] |

### Integration Tests
[Generate end-to-end scenarios covering component interactions]
[Based on complete flow from Map current→desired state]

### Performance Tests
[From Verify success_criteria with thresholds]

### Evidence Template
[How to document test results - from Verify evidence fields]
```

### Step 6: Generate Part 4 - Configuration

Apply **Rule 4: Verify → Configuration Schema**

Analyze evidence requirements and specifications to determine configuration needs:

```yaml
# MOVE Configuration Schema
# Generated from: [Package ID] v[Version]

# === REQUIRED AT DEPLOYMENT ===
# [From specifications - what external services/APIs are needed]

service_name:
  api_key: ""  # Description from context
  endpoint: ""  # Example from specifications

# === OPTIONAL ===
# [From specifications - what can be configured]

settings:
  timeout: 30  # From Verify hard_constraints
  retry_count: 3  # Default based on reliability needs
```

Generate deployment checklist:
```markdown
### Deployment Checklist
- [ ] [Configuration items from schema]
- [ ] [Test execution steps from Verify]
- [ ] [Verification steps from Outcome]
```

### Step 7: Generate Part 5 - Execution

Apply **Rule 5: Exchange → Handoffs**

Generate state tracking and handoff requirements:

```markdown
### State Tracking
| Phase | Status | Date | Notes |
|-------|--------|------|-------|
| Define | Complete | [Today] | Primitives approved |
| Generate | Complete | [Today] | Package created |
| Work | Pending | - | Builder implements |
| Compare | Pending | - | - |
| Learn | Pending | - | - |
| Next | Pending | - | - |

### Handoff Requirements
[From Exchange completion definition]
- Builder→Operator: [What must be delivered]
- Operator→Builder: [What must be provided]

### Compare
[From Verify - how to verify outcomes were met]

### Learn
[Template for post-execution learning]
```

### Step 8: Generate Part 6 - Boundaries

Apply **Rule 3: Map → Boundaries**

Derive scope from Map:

```markdown
## Part 6: Boundaries

### In Scope (Phase 1)
[From Map desired_state + Outcome conditions]
- [Explicit deliverable 1]
- [Explicit deliverable 2]

### Out of Scope
[From Map constraints + context - what's explicitly excluded]
- [Non-deliverable 1]
- [Non-deliverable 2]

### Constraints
[From Map gap.constraints]
- [Technical constraint]
- [Business constraint]
```

### Step 9: Generate Part 7 - Next MOVE

Generate conditional paths:

```markdown
## Part 7: Next MOVE

### If Phase 1 Succeeds
[Analyze Map for expansion opportunities]
- Option 1: [Scope expansion based on out-of-scope items]
- Option 2: [Related capability from context]

### If Phase 1 Fails
[Generate debugging tree mapping failures to components]
- O1 failed → Fix S1 ([Component name])
- O2 failed → Fix S2 ([Component name])
- O3 failed → Fix S3 ([Component name])

### Learning Integration
[How to feed learnings back into future MOVEs]
```

### Step 10: Add Metadata

Generate package metadata:

```yaml
metadata:
  package_id: "[generate from intent/context]"
  version: "1.0"
  created: "[today's date]"
  author: "[from context or prompt]"
  supersedes: null
  reason: "Initial package"
```

### Step 11: Assemble Complete Package

Combine all parts into final document structure:

```markdown
# MOVE Package: [Name]

[Metadata section]

## Part 1: Contract
[Generated content]

## Part 2: Specifications
[Generated content]

## Part 3: Testing
[Generated content]

## Part 4: Configuration
[Generated content]

## Part 5: Execution
[Generated content]

## Part 6: Boundaries
[Generated content]

## Part 7: Next MOVE
[Generated content]

## Validation Checklists

### Design-Time Validation
[Complete checklist from spec]

### Build-Time Validation
[Complete checklist from spec]

### Consumer-Driven Validation
[Complete checklist from spec]

## Sign-Off

**Operator Approval:** [ ] Primitives match intent, package is understandable
**Builder Approval:** [ ] Package is buildable, specifications are feasible

**Date:** _____________
**Signatures:** _____________
```

### Step 12: Run Build-Time Validation

Validate the generated package:

- [ ] Every Outcome has at least one specification
- [ ] Every specification has edge cases
- [ ] Every specification has state machine
- [ ] Every Outcome has test cases
- [ ] Integration tests cover cross-component flows
- [ ] In-scope doesn't contradict out-of-scope

If validation fails, review generation rules and regenerate.

### Step 13: Output the Package

Save the complete package to:
```
packages/[name]/move-package.md
```

Also save the structured data version:
```
packages/[name]/move-package.yaml
```

## Output Format

When generation is complete, provide:

```markdown
## Package Generation Complete

**Package ID:** [ID]
**Version:** 1.0
**Created:** [Date]

**Source Primitives:** $PRIMITIVES_PATH/primitives.yaml
**Output Package:** packages/[name]/move-package.md

### Generation Summary

**Part 1: Contract** ✅ Primitives formatted for agreement
**Part 2: Specifications** ✅ [N] components generated from [N] Outcomes
**Part 3: Testing** ✅ [N] test cases + synthetic data + evidence templates
**Part 4: Configuration** ✅ Schema + deployment checklist
**Part 5: Execution** ✅ State tracking + handoff requirements
**Part 6: Boundaries** ✅ In/out of scope + constraints
**Part 7: Next MOVE** ✅ Success paths + failure tree

### Traceability

**Outcomes → Specifications:**
- O1 → S1: [Component name]
- O2 → S2: [Component name]
- O3 → S3: [Component name]

**Outcomes → Tests:**
- O1 → T1: [Test description]
- O2 → T2: [Test description]
- O3 → T3: [Test description]

**Map → Boundaries:**
- In-scope: [N] items from desired_state
- Out-of-scope: [N] items from constraints

### Build-Time Validation: ✅ PASSED

- [N/N] Outcomes have specifications
- [N/N] Specifications have edge cases
- [N/N] Specifications have state machines
- [N/N] Outcomes have test cases
- Integration tests cover all flows
- No scope contradictions

### Next Steps

1. **Operator Review:** Verify package matches intent
2. **Builder Review:** Confirm technical feasibility
3. **Dual Sign-Off:** Both parties approve before Work phase
4. **Begin Work:** Builder implements specifications

**Status:** Ready for Package Approval Checkpoint
```

## Notes

- Generation is **deterministic**—same primitives always produce same package structure
- Each generated element is **traceable** to its source primitive
- Build-time validation ensures package **completeness** before handoff
- If primitives change, **regenerate** the entire package (don't patch)
- Generation rules prevent **hallucination**—only explicit requirements included
