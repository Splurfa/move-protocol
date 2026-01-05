# MOVE Package Output Templates

This reference documents the structure and templates for complete MOVE-generated packages. Use these templates as guidance when generating or reviewing packages.

## Package Structure Overview

A complete MOVE package contains **seven parts**:

| Part | Purpose | Generated From |
|------|---------|----------------|
| **Part 1: Contract** | The primitives formatted for agreement | All primitives |
| **Part 2: Specifications** | Component specifications | Outcome conditions |
| **Part 3: Testing** | Test framework and data | Outcome + Verify |
| **Part 4: Configuration** | Deployment configuration | Verify + Map constraints |
| **Part 5: Execution** | State tracking and handoffs | Exchange + Flow phases |
| **Part 6: Boundaries** | Scope control | Map (current/desired/gap) |
| **Part 7: Next MOVE** | Conditional paths | Exchange + Outcomes |

**Typical size:** 800-1,200 lines generated from 150-200 lines of primitive input.

## Part 1: Contract Template

```markdown
# PART 1: CONTRACT

## Map

### Current State
[Description from map.current_state.description]

**Actors:**
- [Actor 1]
- [Actor 2]

**Pain Points:**
- [Pain point 1]
- [Pain point 2]

### Desired State
[Description from map.desired_state.description]

**Success Signals:**
- [Signal 1]
- [Signal 2]

### Gap
**Blockers:**
- [Blocker 1]
- [Blocker 2]

**Constraints:**
- [Constraint 1]
- [Constraint 2]

**Dependencies:**
- [Dependency 1]
- [Dependency 2]

---

## Outcome

Phase [N] is complete when all [N] conditions are true:

| # | Condition | Binary Test | Evidence |
|---|-----------|-------------|----------|
| O1 | [What exists] | [Yes/no question] | [Proof method] |
| O2 | [What exists] | [Yes/no question] | [Proof method] |
| O3 | [What exists] | [Yes/no question] | [Proof method] |

**Completion Rule:** [ALL or ANY]

---

## Verify

### Test Scenario
[Description from verify.test_scenario.description]

**Preconditions:**
- [Precondition 1]
- [Precondition 2]

**Inputs:**
- [Input 1]
- [Input 2]

**Duration:** [Duration string]

### Success Criteria
All of the following must be true:
- [Criterion 1] | Evidence: [Source] | Threshold: [Limit]
- [Criterion 2] | Evidence: [Source] | Threshold: [Limit]

### Failure Criteria
Any of the following:
- [Failure condition 1] | Evidence: [Source]
- [Failure condition 2] | Evidence: [Source]

### Hard Constraints
- [Constraint]: [Consequence if violated]

---

## Exchange

### Value Delivered

**To [Party 1]:**
- [Benefit 1]
- [Benefit 2]
- **Value:** [Value justification]

**To [Party 2]:**
- [Benefit 1]
- [Benefit 2]
- **Value:** [Value justification]

### Completion
**Definition:** [When value has transferred]
**Observable:** [How we know]

### Disputes
**Process:** [Resolution mechanism]
**Escalation:** [Final arbiter]

---

## Package Validation

**Operator Validation:**
- [ ] I can explain the Map to a non-technical person
- [ ] The Outcome conditions are binary (yes/no)
- [ ] The Verify criteria produce evidence I can check
- [ ] The Exchange represents real value to me
- [ ] I can provide all Configuration items

**Builder Validation:**
- [ ] I understand the Map (what state changes)
- [ ] I can implement all Outcome conditions
- [ ] I can produce the Verify evidence
- [ ] The Exchange value is worth the effort
- [ ] All specifications are technically feasible
- [ ] All dependencies are accessible

**Work does NOT begin until both parties sign off.**
```

## Part 2: Specifications Template

```markdown
# PART 2: SPECIFICATIONS

## Overview

This system consists of [N] components:

| ID | Component | Purpose |
|----|-----------|---------|
| S1 | [Name] | [One-line purpose from Outcome] |
| S2 | [Name] | [One-line purpose from Outcome] |
| S3 | [Name] | [One-line purpose from Outcome] |

---

## S1: [Component Name]

**Purpose:** [From corresponding Outcome condition]

**Must do:**
- [Required behavior 1]
- [Required behavior 2]
- [Required behavior 3]

**Inputs:**
| Field | Type | Source | Required |
|-------|------|--------|----------|
| [field_name] | [type] | [origin] | [yes/no] |
| [field_name] | [type] | [origin] | [yes/no] |

**Outputs:**
| Field | Type | Consumer | Format |
|-------|------|----------|--------|
| [field_name] | [type] | [who uses it] | [structure] |
| [field_name] | [type] | [who uses it] | [structure] |

**States:**
1. **[State 1]** → **[State 2]** (trigger: [what causes transition])
2. **[State 2]** → **[State 3]** (trigger: [what causes transition])
3. **[State 3]** → **[State 4]** (trigger: [what causes transition])
4. **[State 3]** → **[Error State]** (trigger: [failure condition])

**Edge Cases:**
| # | Condition | Expected Behavior |
|---|-----------|-------------------|
| 1 | [Unusual input/situation] | [How system handles it] |
| 2 | [Error condition] | [Recovery behavior] |
| 3 | [Boundary condition] | [Handling approach] |

**Dependencies:**
- [External system/API 1]
- [External system/API 2]

**Error Handling:**
- [Error type 1]: [How to handle]
- [Error type 2]: [How to handle]

---

[Repeat for S2, S3, etc.]
```

## Part 3: Testing Template

```markdown
# PART 3: TESTING

## Synthetic Test Data

### [Data Category 1]
```json
[Example test data in JSON/YAML format]
```

### [Data Category 2]
```json
[Example test data in JSON/YAML format]
```

**Purpose:** Enables builder to test without production access or real data.

---

## Unit Tests

| Test ID | Component | Description | Setup | Input | Expected Output |
|---------|-----------|-------------|-------|-------|-----------------|
| T1 | S1 | [What's being tested] | [Preconditions] | [Test input] | [Expected result] |
| T2 | S1 | [What's being tested] | [Preconditions] | [Test input] | [Expected result] |
| T3 | S2 | [What's being tested] | [Preconditions] | [Test input] | [Expected result] |

**Coverage:** Each component (S1-SN) has at least 3 unit tests.

---

## Integration Tests

| Test ID | Description | Components | Scenario | Expected Outcome |
|---------|-------------|------------|----------|------------------|
| I1 | [End-to-end flow] | S1 → S2 → S3 | [Test scenario] | [Overall result] |
| I2 | [Error handling path] | S1 → S2 → Error | [Error scenario] | [Recovery result] |

**Coverage:** All critical component interactions tested.

---

## Performance Tests

| Test ID | Metric | Threshold | Test Method |
|---------|--------|-----------|-------------|
| P1 | Response time | <[N] seconds | [How to measure] |
| P2 | Throughput | >[N] per [unit] | [How to measure] |
| P3 | Error rate | <[N]% | [How to measure] |

**Derived from:** Verify success criteria thresholds.

---

## Evidence Template

For each Outcome condition, collect this evidence:

**O1 Evidence:**
- [ ] [Evidence item 1]: [Where to find it]
- [ ] [Evidence item 2]: [Where to find it]

**O2 Evidence:**
- [ ] [Evidence item 1]: [Where to find it]
- [ ] [Evidence item 2]: [Where to find it]

[Repeat for all Outcome conditions]

---

## Test Execution Report Template

```markdown
# Test Execution Report
**Date:** [YYYY-MM-DD]
**Tester:** [Name]

## Unit Tests
- Total: [N]
- Passed: [N]
- Failed: [N]
- Details: [Link to results]

## Integration Tests
- Total: [N]
- Passed: [N]
- Failed: [N]
- Details: [Link to results]

## Performance Tests
| Test | Threshold | Actual | Pass/Fail |
|------|-----------|--------|-----------|
| P1   | <[N]s     | [N]s   | [✅/❌]   |

## Outcome Verification
| Outcome | Binary Test Result | Evidence | Pass/Fail |
|---------|-------------------|----------|-----------|
| O1      | [Yes/No]          | [Link]   | [✅/❌]   |
```
```

## Part 4: Configuration Template

```markdown
# PART 4: CONFIGURATION

## Configuration Schema

```yaml
# === REQUIRED AT DEPLOYMENT ===
# These must be provided before system can operate

[service_category]:
  parameter_name: ""  # Description. Example: "example_value"
  another_param: ""   # Description. Example: "another_example"

[another_category]:
  api_key: ""         # Where to get it. Example: "sk_live_..."
  endpoint: ""        # URL format. Example: "https://api.service.com/v1"

# === OPTIONAL ===
# Defaults are applied if not specified

settings:
  timeout_seconds: 30           # Range: 10-300. Default: 30
  max_retries: 3                # Range: 1-10. Default: 3
  log_level: "info"             # Options: debug|info|warn|error. Default: info
```

**Derived from:** Verify evidence requirements and Map dependencies.

---

## Deployment Checklist

### Pre-Deployment
- [ ] [Step 1: Setup prerequisite]
- [ ] [Step 2: Configure service]
- [ ] [Step 3: Test connection]

### Deployment
- [ ] [Step 4: Deploy component]
- [ ] [Step 5: Run migrations]
- [ ] [Step 6: Verify deployment]

### Post-Deployment
- [ ] [Step 7: Smoke test]
- [ ] [Step 8: Monitor logs]
- [ ] [Step 9: Notify stakeholders]

**Total estimated time:** [N] hours

---

## Environment Variables Template

```bash
# Required
export SERVICE_API_KEY="your_key_here"
export DATABASE_URL="your_connection_string"

# Optional (with defaults)
export TIMEOUT_SECONDS=30
export LOG_LEVEL=info
```

---

## Troubleshooting Guide

| Issue | Symptoms | Solution |
|-------|----------|----------|
| [Common issue 1] | [How to recognize] | [How to fix] |
| [Common issue 2] | [How to recognize] | [How to fix] |
| [Common issue 3] | [How to recognize] | [How to fix] |
```

## Part 5: Execution Template

```markdown
# PART 5: EXECUTION

## State Tracking

| Phase | Status | Date | Actor | Notes |
|-------|--------|------|-------|-------|
| **Define** | Complete | [YYYY-MM-DD] | Operator | Primitives approved |
| **Generate** | Complete | [YYYY-MM-DD] | MOVE | Package created |
| **Work** | In Progress | - | Builder | Implementing specifications |
| **Compare** | Pending | - | Both | Awaiting delivery |
| **Learn** | Pending | - | Both | - |
| **Next** | Pending | - | Operator | - |

---

## Handoff Requirements

### Define → Generate
- [ ] All four primitives completed
- [ ] Design-time validation passed
- [ ] Operator approved primitives

### Generate → Work
- [ ] Package generated successfully
- [ ] Operator validated package
- [ ] Builder validated package
- [ ] Both parties signed off

### Work → Compare
- [ ] All components implemented
- [ ] All tests executed
- [ ] Evidence collected for each Outcome
- [ ] Builder self-verification complete

### Compare → Learn
- [ ] All Outcome conditions verified
- [ ] Evidence reviewed by operator
- [ ] Acceptance criteria met
- [ ] Value transfer confirmed

### Learn → Next
- [ ] Learning document created
- [ ] Insights extracted
- [ ] Next MOVE decision made

---

## Compare (Outcome Verification)

### Verification Matrix

| Outcome | Condition | Binary Test | Evidence Location | Result |
|---------|-----------|-------------|-------------------|--------|
| O1 | [Condition] | [Test] | [Path/URL] | ☐ Pass ☐ Fail |
| O2 | [Condition] | [Test] | [Path/URL] | ☐ Pass ☐ Fail |
| O3 | [Condition] | [Test] | [Path/URL] | ☐ Pass ☐ Fail |

**Overall Result:** ☐ All Pass ☐ At Least One Fail

**Operator Sign-Off:** _____________ Date: _______

---

## Learn (Post-Execution)

### What Worked
- [Success 1]
- [Success 2]

### What Didn't Work
- [Challenge 1]: [How it was resolved]
- [Challenge 2]: [How it was resolved]

### Insights for Future MOVEs
- [Learning 1]
- [Learning 2]

### Primitive Refinements Needed
- [Adjustment to Map/Outcome/Verify/Exchange]
```

## Part 6: Boundaries Template

```markdown
# PART 6: BOUNDARIES

## In Scope (Phase [N])

**Must-Have (Outcome conditions):**
- [Deliverable from O1]
- [Deliverable from O2]
- [Deliverable from O3]

**Supporting Components:**
- [Component from specifications]
- [Component from specifications]

**Deliverables:**
- [Artifact 1]
- [Artifact 2]
- [Artifact 3]

---

## Out of Scope

**Explicitly Excluded:**
- [Non-deliverable 1]: [Why excluded]
- [Non-deliverable 2]: [Why excluded]
- [Non-deliverable 3]: [Why excluded]

**Future Phases:**
- [Potential Phase 2 feature]
- [Potential Phase 3 feature]

---

## Constraints

**Technical:**
- [Constraint from Map]
- [Constraint from Map]

**Business:**
- [Constraint from Map]
- [Constraint from Map]

**Timeline:**
- [Constraint from context]

---

## Dependencies

**External Systems:**
- [System 1]: [Required access/permission]
- [System 2]: [Required access/permission]

**Third-Party Services:**
- [Service 1]: [API/account needed]
- [Service 2]: [API/account needed]

**Operator-Provided:**
- [Item from Exchange.gives]
- [Item from Exchange.gives]
```

## Part 7: Next MOVE Template

```markdown
# PART 7: NEXT MOVE

## If Phase [N] Succeeds

### Option 1: Expand Scope
- [Potential Phase N+1 deliverable]
- [Potential Phase N+1 deliverable]
- **Value:** [Additional benefit]

### Option 2: Related Project
- [Different problem to solve]
- [Different problem to solve]
- **Value:** [Benefit of solving]

### Option 3: Close
- No additional work needed
- Monitor and maintain current system

---

## If Phase [N] Fails

### Debugging Tree

**If O1 failed ([Condition]):**
1. Check [Component S1]: [Diagnostic step]
2. Verify [Dependency]: [Validation step]
3. Test [Integration point]: [Test method]
4. Fix: [Likely solution]

**If O2 failed ([Condition]):**
1. Check [Component S2]: [Diagnostic step]
2. Verify [Dependency]: [Validation step]
3. Test [Integration point]: [Test method]
4. Fix: [Likely solution]

[Repeat for each Outcome condition]

---

## Learning Integration

### Refinement Process
1. Document what failed and why
2. Identify which primitive needs adjustment
3. Update primitive with new information
4. Regenerate package
5. Re-validate with both parties

### Pattern Library
If similar projects exist, extract reusable patterns:
- [Pattern 1]: [What's reusable]
- [Pattern 2]: [What's reusable]

---

## Cost Analysis

### Phase [N] Costs
- Build cost: $[Amount] ([Hours] hours @ $[Rate]/hr)
- Operating cost: $[Amount]/[period]

### Value Delivered
- [Benefit 1]: $[Amount]/[period]
- [Benefit 2]: $[Amount]/[period]

### ROI Calculation
- Total value: $[Amount]/year
- Total cost: $[Amount] (one-time) + $[Amount]/year (operating)
- Payback period: [N] months
- 3-year ROI: [N]%

**Decision:** ☐ Proceed to Phase [N+1] ☐ Close ☐ Refine and retry
```

## Complete Package Size Reference

| Section | Typical Lines | Generated From |
|---------|--------------|----------------|
| Part 1: Contract | 80-120 | Primitives (formatted) |
| Part 2: Specifications | 200-400 | Outcome conditions |
| Part 3: Testing | 150-300 | Outcome + Verify |
| Part 4: Configuration | 80-150 | Verify + Map |
| Part 5: Execution | 100-150 | Exchange + Flow |
| Part 6: Boundaries | 60-100 | Map |
| Part 7: Next MOVE | 80-120 | Exchange + Outcomes |
| **Total** | **750-1,340** | **~150-200 primitive lines** |

**Compression ratio:** Approximately **5-7x** (primitives → package).

## Using These Templates

### For Operators
Review generated packages against these templates to ensure:
- All seven parts are present
- Each part follows expected structure
- Nothing critical is missing

### For Builders
Use templates to understand:
- What information will be provided
- How to structure implementation
- What evidence needs to be collected

### For Tool Developers
Implement MOVE generation using these templates as output format specifications.

## Next Steps

- See primitive input format: [Primitive Schemas](primitive-schemas.md)
- Study a complete example: [Don's Intake Tool](../../packages/don-intake/move-package.md)
- Learn to validate packages: [Validating Packages Guide](../guides/validating-packages.md)
- Understand the concepts: [Four Primitives Explained](../concepts/four-primitives.md)
