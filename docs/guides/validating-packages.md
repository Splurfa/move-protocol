# How to Validate MOVE Packages

This guide explains how to validate MOVE packages at each stage: design-time (primitives), build-time (package), and execution-time (delivery). Quality assurance is critical for successful coordination.

**Key Principle:** Work does NOT begin until both operator and builder validate the package.

## Validation Philosophy

MOVE uses **multi-layer validation** inspired by API contract testing:

| Layer | When | What | Who |
|-------|------|------|-----|
| **Design-Time** | After primitives completed | Are inputs complete and coherent? | Operator |
| **Build-Time** | After package generated | Does package match primitives? Is it buildable? | Both |
| **Execution-Time** | After implementation | Do outcomes match evidence? | Both |

Each layer catches different problems. Skip any layer and you risk failure.

## Design-Time Validation (Primitives)

Validate primitives BEFORE generating the package.

### Primitive Completeness Checklist

Run through these checks for each primitive:

#### Map Completeness

- [ ] **Current state** describes observable behavior (not feelings)
- [ ] **Actors** lists all people/systems involved
- [ ] **Pain points** are specific and measurable (not "it's frustrating")
- [ ] **Desired state** describes observable outcome (not activities)
- [ ] **Success signals** are concrete (not "better performance")
- [ ] **Blockers** identify what prevents transition
- [ ] **Constraints** specify what cannot change
- [ ] **Dependencies** list required integrations/access
- [ ] **Systems** names existing infrastructure
- [ ] **Stakeholders** includes everyone affected

**Red Flags:**
- Vague language: "improve efficiency" instead of "reduce time from 30 min to 5 min"
- Missing constraints: Operator assumes builder knows what can't change
- No stakeholders: Missing people who will be affected

#### Outcome Completeness

- [ ] Each condition is **binary** (yes/no, not "mostly works")
- [ ] Each condition is **observable** (someone could verify it exists)
- [ ] Each condition has a **specific test** (not "should work well")
- [ ] **Evidence** is tangible (logs, screenshots, metrics—not opinions)
- [ ] Conditions together constitute **"done"** (nothing missing)
- [ ] No subjective criteria ("users are happy" → "user completes task in <3 clicks")

**Red Flags:**
- Subjective conditions: "System is user-friendly"
- No evidence method: "Works correctly" without specifying how to verify
- Partial states: "Mostly accurate" instead of ">90% accuracy"

#### Verify Completeness

- [ ] **Test scenario** uses realistic volume (not just one test case)
- [ ] **Preconditions** are explicit (system deployed, test data ready)
- [ ] **Inputs** include variety (edge cases, not just happy path)
- [ ] **Success criteria** map to each Outcome condition
- [ ] **Evidence sources** are specified (which logs, APIs, metrics)
- [ ] **Thresholds** are quantitative (">90%" not "good enough")
- [ ] **Failure criteria** are explicit (not just "didn't pass success")
- [ ] **Hard constraints** identify deal-breakers

**Red Flags:**
- Trivial test: "Send one email and see if it works"
- Missing failure criteria: Only defines success, not rejection
- No thresholds: "Should be accurate" instead of ">95% accuracy"

#### Exchange Completeness

- [ ] **Both parties** have real stakes (not one-sided)
- [ ] **Gives** are specific (actual items, not vague promises)
- [ ] **Gets** quantify value ("$500/month savings" not "better outcomes")
- [ ] **Value** explains why it's worth it to each party
- [ ] **Completion** ties to Outcome conditions (not arbitrary approval)
- [ ] **Observable** specifies how to verify completion
- [ ] **Dispute process** exists and is fair

**Red Flags:**
- Only logistics: "Builder delivers by Friday" without defining value
- One-sided: Only operator benefits
- Subjective completion: "When client is satisfied"

### Coherence Check

Primitives must be consistent with each other:

- [ ] **Outcomes are achievable** from Map's desired state
- [ ] **Verify criteria** map to Outcome conditions (every outcome has verification)
- [ ] **Exchange value** justifies the work (ROI makes sense)
- [ ] **Map constraints** don't contradict Outcomes
- [ ] **Verify test scenario** is feasible given Map context

**Example Incoherence:**
- Map says "Must work with Office 365" but Outcome requires Gmail integration
- Verify requires 1000 test cases but Exchange budget is $500 (not enough time)
- Outcome says "100% accuracy" but Verify allows 10% error rate

## Build-Time Validation (Package)

After MOVE generates the package, both parties validate BEFORE work begins.

### Operator Validation Checklist

The operator reviews the generated package and confirms:

#### Package Matches Intent

- [ ] I can explain the **Map** to a non-technical person
- [ ] The **Outcome** conditions match what I consider "done"
- [ ] The **Verify** criteria will prove the system works for my use case
- [ ] The **Exchange** represents real value to me

#### Specifications Are Understandable

- [ ] I understand what each component (S1, S2, etc.) is supposed to do
- [ ] The edge cases make sense for my business context
- [ ] The test cases cover situations I care about

#### Feasibility

- [ ] I can provide all items in the **Configuration Schema**
- [ ] The **deployment checklist** steps are feasible for me
- [ ] The timeline in **Execution tracking** is realistic

#### Boundaries Are Clear

- [ ] **In-scope** items match what I expect in Phase 1
- [ ] **Out-of-scope** items are acceptable exclusions (not missing essentials)
- [ ] **Constraints** reflect my actual limitations

**If any item above is unchecked:** Provide feedback, refine primitives, regenerate package.

### Builder Validation Checklist

The builder reviews the package and confirms:

#### Technical Feasibility

- [ ] I understand what **system state changes** (Map describes)
- [ ] I can implement all **Outcome** conditions with available technology
- [ ] All **dependencies** are accessible to me (APIs, services, credentials)
- [ ] The **configuration schema** includes everything I need to deploy

#### Specifications Are Sufficient

- [ ] Every component specification has enough detail to implement
- [ ] Edge cases are technically feasible to handle
- [ ] State machines are complete (no missing transitions)
- [ ] Input/output definitions are clear

#### Testing Is Feasible

- [ ] I can produce the **evidence** specified in Verify
- [ ] Test scenarios are executable with available resources
- [ ] Success/failure thresholds are measurable

#### Value Exchange Makes Sense

- [ ] The **Exchange** value is worth my effort
- [ ] The **completion definition** is verifiable (I can prove I delivered)
- [ ] The **dispute process** is fair

**If any item above is unchecked:** Provide feedback on what's missing or infeasible. Operator refines primitives, regenerates package, both re-validate.

### Consumer-Driven Validation (Dual Sign-Off)

The package is NOT complete until both parties explicitly approve:

```markdown
## Package Validation Status

**Operator Validation:**
- [ ] Package matches my intent
- [ ] I can provide all configuration items
- [ ] I approve this package for implementation

Signed: _________________ Date: _______

**Builder Validation:**
- [ ] All specifications are technically feasible
- [ ] I can produce the required evidence
- [ ] I approve this package and commit to delivery

Signed: _________________ Date: _______
```

**Critical:** Work does NOT begin until both checkboxes are marked and signatures collected.

## Execution-Time Validation (Delivery)

After the builder implements, validate that outcomes are met.

### Evidence Collection

For each Outcome condition, collect the specified evidence:

**Example from O1:**
```
O1: Recording interface exists
Evidence: Screenshot of UI in each state (idle, recording, stopped)
```

**Evidence Checklist:**
- [ ] Evidence collected for **every** Outcome condition
- [ ] Evidence format matches specification (screenshot, log, API response)
- [ ] Evidence includes timestamps where applicable
- [ ] Evidence is stored and accessible for review

### Outcome Verification

Review evidence against binary tests:

| Outcome | Binary Test | Evidence | Pass/Fail |
|---------|-------------|----------|-----------|
| O1 | Can user open UI and start recording? | Screenshot showing UI loaded and record button | ✅ Pass |
| O2 | Does system extract summary/assignee/date? | Screenshot showing extracted fields | ✅ Pass |
| O3 | Does email send within 5 minutes? | SendGrid log with timestamp | ✅ Pass |
| O4 | Does calendar event appear? | Google Calendar API response | ❌ Fail |

**Verification Rules:**
- Each test is binary: Pass or Fail (no "mostly pass")
- If Outcome says "ALL", every condition must pass
- If any condition fails, overall verification fails

### Acceptance Criteria

Before accepting delivery:

- [ ] **All** Outcome conditions passed (or "ANY" if specified in completion_rule)
- [ ] **Evidence** collected and reviewed for each condition
- [ ] **Verify** test scenario executed (not just isolated tests)
- [ ] **Success criteria** thresholds met (>90% accuracy, <2s response, etc.)
- [ ] **No failure criteria** triggered
- [ ] **Hard constraints** not violated

### If Verification Fails

Follow the debugging tree in Part 7 (Next MOVE):

**Example:**
```
If O4 failed (calendar event):
1. Check Google Calendar API credentials
2. Verify API permissions (can write to calendar)
3. Test API call manually with sample data
4. Review error logs for API calls
5. Fix identified issue
6. Re-run verification
```

**Rules:**
- Identify which specific Outcome failed
- Use debugging tree to isolate root cause
- Fix issue
- Re-verify (collect new evidence)
- Don't accept delivery until all Outcomes pass

## Validation Tools

### Manual Validation

Use the checklists above and document results:

```markdown
# Validation Report: [Package Name]

## Design-Time Validation
- Primitives completed: [Date]
- Operator approval: ✅
- Issues found: None

## Build-Time Validation
- Package generated: [Date]
- Operator validation: ✅ [Date]
- Builder validation: ✅ [Date]
- Refinement cycles: 1
- Changes made: Clarified O2 binary test

## Execution-Time Validation
- Implementation completed: [Date]
- Evidence collected: ✅
- Outcome results:
  - O1: ✅ Pass
  - O2: ✅ Pass
  - O3: ✅ Pass
  - O4: ✅ Pass
- Final acceptance: ✅ [Date]
```

### Future: MOVE Linter

A `move-lint` CLI tool is planned for automated validation:

```bash
# Validate primitives
move-lint primitives.yaml

# Validate generated package
move-lint package.md

# Validate evidence
move-lint verify --evidence evidence/
```

Output:
```
✅ Map: Complete
✅ Outcome: All conditions binary
❌ Verify: Missing threshold for criterion V2
✅ Exchange: Both parties have value

FAIL: 1 validation error
```

## Common Validation Failures

| Failure | Detection | Fix |
|---------|-----------|-----|
| **Vague outcomes** | Design-time: Condition not binary | Rewrite with specific yes/no test |
| **Missing evidence** | Build-time: Operator can't provide it | Add evidence collection method to Verify |
| **Infeasible specification** | Build-time: Builder says can't build | Operator adjusts scope, regenerates |
| **Outcomes don't match intent** | Build-time: Operator review | Refine primitives, regenerate |
| **Evidence doesn't match outcome** | Execution-time: Verification fails | Fix implementation, re-verify |

## Best Practices

1. **Validate early and often** - Don't wait until execution to find problems
2. **Document validation results** - Create validation reports for each layer
3. **Be honest in builder validation** - Better to flag infeasibility before work starts
4. **Collect evidence systematically** - Don't rely on memory or informal checks
5. **Use the debugging tree** - Part 7 maps failures to components for efficient fixes

## Next Steps

- Review complete example: [Don's intake tool package](../../packages/don-intake/move-package.md)
- Understand primitives: [Four Primitives Explained](../concepts/four-primitives.md)
- See primitive schemas: [YAML Schema Reference](../reference/primitive-schemas.md)
- Study package structure: [Output Templates](../reference/output-templates.md)
