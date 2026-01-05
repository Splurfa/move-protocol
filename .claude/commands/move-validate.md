# MOVE Validate: Validate Existing Package

Validate the MOVE package at: **$PACKAGE_PATH**

## Purpose

Run comprehensive multi-layer validation on an existing MOVE package to ensure:
- Primitives are complete and coherent
- Package is buildable and matches intent
- All generation rules were followed
- Both parties can approve and execute

## Instructions

### Step 1: Read the Specification

Reference `spec/MOVE-PROTOCOL-v1.0.md` Part 4: Validation Gates for:
- Design-Time Validation (Primitives)
- Build-Time Validation (Package)
- Consumer-Driven Validation (Dual Sign-off)

### Step 2: Load the Package

Read the package from:
```
$PACKAGE_PATH
```

Verify it contains:
- [ ] Metadata section
- [ ] Part 1: Contract (all four primitives)
- [ ] Part 2: Specifications
- [ ] Part 3: Testing
- [ ] Part 4: Configuration
- [ ] Part 5: Execution
- [ ] Part 6: Boundaries
- [ ] Part 7: Next MOVE

If any part is missing, report structural failure.

## Layer 1: Design-Time Validation (Primitives)

Validate the primitives in Part 1 are complete and coherent.

### Primitive Completeness Check

**Map:**
- [ ] Has `current_state` with description, actors, pain_points
- [ ] Has `desired_state` with description, success_signals
- [ ] Has `gap` with blockers, constraints, dependencies
- [ ] Has `context` with systems, stakeholders, timeline
- [ ] Current state is observable (not vague)
- [ ] Desired state is different from current (not "make it better")
- [ ] Gap identifies specific blockers (not "it's hard")
- [ ] Context specifies constraints and dependencies

**Outcome:**
- [ ] Has at least one condition
- [ ] Each condition has: id, condition, binary_test, evidence
- [ ] Each condition is binary (yes/no, not "mostly works")
- [ ] Each condition is observable (someone could verify)
- [ ] Each condition has concrete test method (not "user should be happy")
- [ ] Has completion_rule ("ALL" or "ANY")

**Verify:**
- [ ] Has `test_scenario` with description, preconditions, inputs, duration
- [ ] Has `success_criteria` array with criterion, evidence, threshold
- [ ] Has `failure_criteria` array with criterion, evidence
- [ ] Has `hard_constraints` array with constraint, consequence
- [ ] Evidence is tangible (logs, screenshots, metrics—not opinions)
- [ ] Failure criteria are explicit (not just "not success")
- [ ] Collection methods are feasible

**Exchange:**
- [ ] Has at least two parties
- [ ] Each party has: party name, gives[], gets[], value
- [ ] Each gives/gets item has: item description, type
- [ ] Has `completion` with definition, observable
- [ ] Has `disputes` with process, escalation
- [ ] Value is specific (not "better outcomes")
- [ ] Completion is observable (not subjective)

### Coherence Check

Cross-primitive validation:

- [ ] **Outcomes are achievable from Map's desired state** - Each O condition is implied by desired_state
- [ ] **Verify criteria map to Outcome conditions** - Each success criterion validates an Outcome
- [ ] **Exchange value justifies the work** - Cost/benefit makes sense
- [ ] **No contradictions** - Primitives don't conflict with each other

### Report Design-Time Results

```markdown
## Design-Time Validation

### Primitive Completeness
- Map: [✅ PASS | ❌ FAIL] - [Issues if any]
- Outcome: [✅ PASS | ❌ FAIL] - [Issues if any]
- Verify: [✅ PASS | ❌ FAIL] - [Issues if any]
- Exchange: [✅ PASS | ❌ FAIL] - [Issues if any]

### Coherence
- Outcomes achievable from Map: [✅ PASS | ❌ FAIL]
- Verify maps to Outcomes: [✅ PASS | ❌ FAIL]
- Exchange justifies work: [✅ PASS | ❌ FAIL]
- No contradictions: [✅ PASS | ❌ FAIL]

**Design-Time Status:** [✅ PASSED | ❌ FAILED]
```

## Layer 2: Build-Time Validation (Package)

Validate the generated package is complete and traceable.

### Specification Coverage

- [ ] **Every Outcome has at least one specification** - Count O conditions vs S components
- [ ] **Every specification has edge cases** - Each S section has edge case table
- [ ] **Every specification has state machine** - Each S section has states
- [ ] **Specifications are traceable** - Each S references its source O condition

### Test Coverage

- [ ] **Every Outcome has test cases** - Count O conditions vs T test cases
- [ ] **Every specification has unit tests** - Each S has corresponding tests
- [ ] **Integration tests cover cross-component flows** - End-to-end scenarios exist
- [ ] **Synthetic test data provided** - Builder can test without production access
- [ ] **Evidence templates included** - Part 3 shows how to capture proof

### Boundary Clarity

- [ ] **In-scope items are explicit** - Part 6 lists concrete deliverables
- [ ] **Out-of-scope items are explicit** - Part 6 lists exclusions
- [ ] **In-scope doesn't contradict out-of-scope** - No overlap or conflict
- [ ] **Constraints are explicit** - Part 6 lists technical/business constraints
- [ ] **Boundaries trace to Map** - In-scope from desired_state, out-of-scope from constraints

### Configuration Completeness

- [ ] **Schema exists** - Part 4 has YAML config schema
- [ ] **Required vs optional is clear** - Schema separates REQUIRED and OPTIONAL sections
- [ ] **Deployment checklist exists** - Part 4 has step-by-step deployment
- [ ] **Configuration traces to specifications** - Config items map to S components

### Execution Readiness

- [ ] **State tracking exists** - Part 5 has phase tracking table
- [ ] **Handoff requirements defined** - Part 5 specifies what transfers when
- [ ] **Compare process defined** - Part 5 shows how to verify outcomes
- [ ] **Learning template exists** - Part 5 has post-execution learning section

### Next MOVE Completeness

- [ ] **Success paths defined** - Part 7 shows options if phase succeeds
- [ ] **Failure tree exists** - Part 7 maps O failures to S components
- [ ] **Learning integration defined** - Part 7 shows how to feed back learnings

### Report Build-Time Results

```markdown
## Build-Time Validation

### Specification Coverage
- Outcome → Specification mapping: [N/N] ✅
- Edge cases: [N/N] ✅
- State machines: [N/N] ✅
- Traceability: [✅ PASS | ❌ FAIL]

### Test Coverage
- Outcome → Test mapping: [N/N] ✅
- Unit tests: [N/N] ✅
- Integration tests: [✅ PASS | ❌ FAIL]
- Synthetic data: [✅ PASS | ❌ FAIL]
- Evidence templates: [✅ PASS | ❌ FAIL]

### Boundary Clarity
- In-scope explicit: [✅ PASS | ❌ FAIL]
- Out-of-scope explicit: [✅ PASS | ❌ FAIL]
- No contradictions: [✅ PASS | ❌ FAIL]
- Constraints explicit: [✅ PASS | ❌ FAIL]

### Other Parts
- Configuration: [✅ PASS | ❌ FAIL]
- Execution: [✅ PASS | ❌ FAIL]
- Next MOVE: [✅ PASS | ❌ FAIL]

**Build-Time Status:** [✅ PASSED | ❌ FAILED]
```

## Layer 3: Consumer-Driven Validation

Generate checklists for both parties to validate.

### Operator Validation Checklist

```markdown
## Operator Validation

Please review the package and confirm:

- [ ] I can explain the Map to a non-technical person
- [ ] The Outcome conditions are binary (yes/no, no "mostly works")
- [ ] The Verify criteria produce evidence I can actually check
- [ ] The Exchange represents real value to me
- [ ] I can provide all items in the Configuration Schema
- [ ] The In-Scope items match my intent
- [ ] The Out-of-Scope exclusions are acceptable
- [ ] I understand when value transfers (Exchange completion)
- [ ] I accept the dispute resolution process

**Operator Approval:** [ ] YES, this package matches my intent
**Date:** _____________
**Signature:** _____________
```

### Builder Validation Checklist

```markdown
## Builder Validation

Please review the package and confirm:

- [ ] I understand what system state changes (Map)
- [ ] I can implement all Outcome conditions
- [ ] I can produce the evidence specified in Verify
- [ ] The Exchange value is worth the effort
- [ ] All component specifications are technically feasible
- [ ] All dependencies are accessible to me
- [ ] The configuration requirements are achievable
- [ ] The test scenarios are executable
- [ ] The deployment checklist is complete

**Builder Approval:** [ ] YES, this package is buildable
**Date:** _____________
**Signature:** _____________
```

### Report Consumer-Driven Results

```markdown
## Consumer-Driven Validation

**Operator Checklist:** Generated (awaiting review)
**Builder Checklist:** Generated (awaiting review)

**Status:** ⏳ Awaiting dual sign-off

**Next Action:** Both parties must review and approve before proceeding to Work phase
```

## Overall Validation Report

Generate comprehensive validation summary:

```markdown
# MOVE Package Validation Report

**Package:** $PACKAGE_PATH
**Validated:** [Date and time]
**Validator:** [Who ran validation]

---

## Summary

| Layer | Status | Issues |
|-------|--------|--------|
| Design-Time (Primitives) | [✅ PASS | ❌ FAIL] | [Count] |
| Build-Time (Package) | [✅ PASS | ❌ FAIL] | [Count] |
| Consumer-Driven (Sign-off) | [⏳ PENDING | ✅ APPROVED] | - |

**Overall Status:** [✅ VALID | ❌ INVALID | ⏳ AWAITING APPROVAL]

---

## Design-Time Validation
[Include full results from Layer 1]

## Build-Time Validation
[Include full results from Layer 2]

## Consumer-Driven Validation
[Include full results from Layer 3]

---

## Issues Found

[If any validation failed, list all issues with references to spec]

### Critical Issues (Package Invalid)
- [Issue 1]
- [Issue 2]

### Warnings (Should Fix)
- [Warning 1]
- [Warning 2]

---

## Recommendations

[If issues found:]
1. Address critical issues by refining primitives
2. Regenerate package using `move-generate.md`
3. Re-validate until all layers pass

[If validation passed:]
1. Present package to Operator for approval
2. Present package to Builder for approval
3. Obtain dual sign-off on Package Approval checkpoint
4. Proceed to Work phase

---

**Validation Complete**
```

## Output Format

Save validation report to:
```
$PACKAGE_PATH/../validation-report.md
```

And output summary to console.

## Notes

- Validation is **multi-layer**: primitives, package structure, and consumer approval
- **Design-Time failures** require primitive refinement and regeneration
- **Build-Time failures** indicate generation rule violations
- **Consumer-Driven validation** requires human judgment—can't be automated
- If validation fails, **do not proceed** to Work phase
- Validation reports create **audit trail** for disputes
- Re-run validation after any package changes
