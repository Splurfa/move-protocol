# MOVE Protocol v1.0

**Version:** 1.0
**Date:** 2026-01-04
**Status:** Canonical Specification

---

## Philosophical Anchor

> **"If a project cannot answer the four MOVE questions explicitly, it is unsafe to build."**

- No Map = undefined territory, scope creep inevitable
- No Outcome = no shared definition of "done", endless iteration
- No Verify = no proof, trust-based acceptance
- No Exchange = misaligned incentives, value asymmetry

MOVE inherits this philosophy from **SMALL Protocol**: minimal primitives, maximum coordination, explicit answers to essential questions.

---

## What MOVE Is

MOVE is a **generative coordination layer** between operator intent and builder execution.

**Input:** Four primitives answered by the operator
**Output:** Complete builder-ready documentation package
**Function:** Generate specifications, tests, configuration, boundaries—everything the build requires

The operator answers four questions. MOVE generates the rest.

```
Operator → Four Primitives → MOVE → 7-Part Package → Builder
```

### What MOVE Is Not

- **Not an execution protocol** — MOVE generates documentation; builders execute
- **Not a platform** — MOVE is portable, file-based, no vendor lock-in
- **Not a framework** — MOVE generates outputs compatible with any framework (IEEE 830, user stories, Gherkin)

---

## Part 1: The Four Primitives (Input)

These are the *only* inputs required from the operator.

### Primitive 1: Map

**Question:** Where are we? Where are we going?

**Purpose:** Define the territory the work crosses. Establishes context, constraints, and the gap between current and desired states.

#### Completion Template

Answer these questions:

1. **Current State:** What happens today? Describe the process, pain, or problem.
2. **Desired State:** What should happen instead? Describe the transformed situation.
3. **Gap:** What prevents the transition? Blockers, constraints, dependencies.
4. **Context:** Who's involved? What systems exist? What can't change?

#### Validation Checklist

- [ ] Current state is observable (someone could see it happening)
- [ ] Desired state is different from current (not "make it better")
- [ ] Gap identifies specific blockers (not "it's hard")
- [ ] Context specifies constraints and dependencies

#### Common Pitfalls

| Pitfall | Problem | Fix |
|---------|---------|-----|
| "Improve efficiency" | Vague, not observable | "Reduce manual processing from 30 min to 0" |
| Missing constraints | Scope creep | "Must work with existing CRM" |
| No stakeholders | Unknown dependencies | "Don (owner), Secretary (displaced)" |

#### Schema

```yaml
map:
  current_state:
    description: string  # Observable situation today
    actors: string[]     # Who's involved
    pain_points: string[] # What's wrong
  desired_state:
    description: string  # Observable situation after
    success_signals: string[] # How we know we're there
  gap:
    blockers: string[]   # What prevents transition
    constraints: string[] # What can't change
    dependencies: string[] # External requirements
  context:
    systems: string[]    # Existing infrastructure
    stakeholders: string[] # People affected
    timeline: string     # Any time constraints
```

---

### Primitive 2: Outcome

**Question:** What exists when we're done?

**Purpose:** Define binary conditions for success. Not activities—observable states that either exist or don't.

#### Completion Template

For each outcome, answer:

1. **Condition:** What observable thing exists?
2. **Binary Test:** How do we verify it's true? (Yes/No only)
3. **Evidence:** What proof demonstrates the condition is met?

#### Validation Checklist

- [ ] Each condition is binary (exists or doesn't, not "mostly works")
- [ ] Each condition is observable (someone could verify it)
- [ ] Each condition has a test (not "user should be happy")
- [ ] Conditions together constitute "done"

#### Common Pitfalls

| Pitfall | Problem | Fix |
|---------|---------|-----|
| "System should be fast" | Not measurable | "Response time <2 seconds" |
| "Users are satisfied" | Subjective | "User completes task in <3 clicks" |
| "Works correctly" | Undefined | "Passes test cases T1-T10" |

#### Schema

```yaml
outcome:
  conditions:
    - id: "O1"
      condition: string      # What exists
      binary_test: string    # Yes/No verification
      evidence: string       # Proof method
    - id: "O2"
      condition: string
      binary_test: string
      evidence: string
  completion_rule: "ALL" | "ANY"  # How conditions combine
```

---

### Primitive 3: Verify

**Question:** How do we prove it worked?

**Purpose:** Specify evidence, not just criteria. What artifacts, measurements, or observations constitute proof?

#### Completion Template

Define:

1. **Test Scenario:** What situation triggers verification?
2. **Success Criteria:** What specific evidence demonstrates success?
3. **Failure Criteria:** What specific evidence demonstrates failure?
4. **Evidence Collection:** How is proof captured and stored?

#### Validation Checklist

- [ ] Evidence is tangible (logs, screenshots, metrics—not opinions)
- [ ] Success criteria map to Outcome conditions
- [ ] Failure criteria are explicit (not just "not success")
- [ ] Collection method is feasible (can actually be captured)

#### Common Pitfalls

| Pitfall | Problem | Fix |
|---------|---------|-----|
| "Should work well" | No measurement | "Execution log shows <2s response" |
| Missing failure criteria | No rejection boundary | "If >5% error rate, FAIL" |
| Untraceable evidence | Can't prove it happened | "Screenshot with timestamp" |

#### Schema

```yaml
verify:
  test_scenario:
    description: string    # What situation triggers test
    preconditions: string[] # What must be true before
    inputs: string[]       # What goes in
    duration: string       # How long test runs
  success_criteria:
    - criterion: string    # What must happen
      evidence: string     # How we prove it
      threshold: string    # Quantitative bound (if applicable)
  failure_criteria:
    - criterion: string    # What triggers rejection
      evidence: string     # How we detect it
  hard_constraints:
    - constraint: string   # Absolute limits
      consequence: string  # What happens if violated
```

---

### Primitive 4: Exchange

**Question:** What value moves between parties?

**Purpose:** Define real stakes for both sides. Not logistics—what each party actually gains.

#### Completion Template

For each party, answer:

1. **Gives:** What does this party contribute?
2. **Gets:** What does this party receive?
3. **Value:** Why is this worth it to them?

Then define:

4. **Completion:** When has value transferred?
5. **Disputes:** How are disagreements resolved?

#### Validation Checklist

- [ ] Both parties have real stakes (not one-sided)
- [ ] Value is specific (not "better outcomes")
- [ ] Completion is observable (not "when they're satisfied")
- [ ] Dispute process exists

#### Common Pitfalls

| Pitfall | Problem | Fix |
|---------|---------|-----|
| "Deliver by Friday" | Logistics, not value | "$500/month labor savings" |
| One-sided value | Misaligned incentives | "Builder gets portfolio piece" |
| "When client approves" | Subjective completion | "When all O1-O4 pass verification" |

#### Schema

```yaml
exchange:
  parties:
    - party: string        # Who (Operator, Builder, etc.)
      gives:
        - item: string     # What they contribute
          type: "money" | "time" | "asset" | "capability"
      gets:
        - item: string     # What they receive
          type: "money" | "outcome" | "asset" | "capability"
      value: string        # Why it's worth it to them
  completion:
    definition: string     # When value has transferred
    observable: string     # How we know
  disputes:
    process: string        # How disagreements are resolved
    escalation: string     # Who decides if unresolved
```

---

## Part 2: The Generative Function

MOVE transforms four primitives into a complete 7-part package.

### Transformation Rules

```
INPUT: Completed primitives (Map, Outcome, Verify, Exchange)
       ↓
PROCESS: Generation rules (below)
       ↓
OUTPUT: 7-part builder-ready package
```

### Primitive → Output Mapping

| Primitive | Generates |
|-----------|-----------|
| **Map** | Part 1 (Contract context), Part 6 (Boundaries) |
| **Outcome** | Part 1 (Contract conditions), Part 2 (Specifications), Part 3 (Tests) |
| **Verify** | Part 3 (Testing framework), Part 4 (Configuration), Part 5 (Execution tracking) |
| **Exchange** | Part 1 (Contract stakes), Part 5 (Handoffs), Part 7 (Next steps) |

### Generation Rules

#### Rule 1: Outcome → Specifications

Each Outcome condition generates a component specification:

```
O1: "Recording interface exists" → S1: Recording UI Specification
O2: "Summary extracted"         → S3: Extraction Specification
O3: "Email sent"                → S5: Email Dispatch Specification
O4: "Calendar event created"    → S6: Calendar Integration Specification
```

Each specification includes:
- Purpose (from Outcome condition)
- Must-do requirements (from Outcome binary test)
- Edge cases (generated from context)
- State machine (derived from workflow)

#### Rule 2: Outcome → Test Cases

Each Outcome condition generates at least one test case:

```
O1 → T1: "Recording UI loads and functions"
O2 → T2: "Extraction produces valid summary, assignee, date"
O3 → T3: "Email delivered within time threshold"
O4 → T4: "Calendar event created with correct date"
```

#### Rule 3: Map → Boundaries

Current state + Desired state → In-scope
Constraints + Context → Out-of-scope

```
Map says: "Automate intake meetings"
In-scope: Recording, transcription, extraction, email, calendar
Out-of-scope: CRM integration, multi-language, video recording
```

#### Rule 4: Verify → Configuration Schema

Evidence requirements determine configuration needs:

```
Verify says: "Email delivered via SendGrid"
Config needs: SendGrid API key, from address, template ID
```

#### Rule 5: Exchange → Handoffs

Value transfer points determine handoff requirements:

```
Exchange says: "Builder delivers when O1-O4 pass"
Handoff: Deployment checklist, verification evidence, operator sign-off
```

---

## Part 3: The 7-Part Output Structure

A complete MOVE package contains seven parts:

### Part 1: Contract

The primitives themselves, formatted for agreement:

```markdown
## Part 1: Contract

### Map
[Current → Desired state, gap, context]

### Outcome
| # | Condition | Binary Test | Evidence |
|---|-----------|-------------|----------|
| O1 | [What exists] | [Yes/No test] | [Proof method] |

### Verify
[Test scenario, success criteria, failure criteria]

### Exchange
[Parties, value, completion definition]
```

### Part 2: Specifications

Component specifications derived from Outcomes:

```markdown
## Part 2: Specifications

### S1: [Component Name]

**Purpose:** [From Outcome condition]

**Must do:**
- [Required behavior 1]
- [Required behavior 2]

**Inputs:**
- [Data/event that triggers this component]

**Outputs:**
- [Data/artifact this component produces]

**States:**
1. Idle → Active (trigger)
2. Active → Processing (action)
3. Processing → Complete (success)
4. Processing → Error (failure)

**Edge Cases:**
| Condition | Behavior |
|-----------|----------|
| [Edge case 1] | [How to handle] |
```

### Part 3: Testing

Test framework derived from Verify:

```markdown
## Part 3: Testing

### Synthetic Test Data
[Generated data for builder testing without production access]

### Unit Tests
| Test | Setup | Input | Expected |
|------|-------|-------|----------|
| T1   | [Precondition] | [Input] | [Result] |

### Integration Tests
[End-to-end scenarios covering component interactions]

### Performance Tests
[Load, timing, and threshold tests from Verify criteria]

### Evidence Template
[How to document test results for verification]
```

### Part 4: Configuration

Configuration schema derived from specifications:

```markdown
## Part 4: Configuration

### Schema
```yaml
# === REQUIRED AT DEPLOYMENT ===
service:
  api_key: ""      # Description, example
  endpoint: ""     # Description, example

# === OPTIONAL ===
settings:
  timeout: 30      # Default value, range
```

### Deployment Checklist
- [ ] [Step 1]
- [ ] [Step 2]
- [ ] [Verification step]
```

### Part 5: Execution

State tracking and handoffs:

```markdown
## Part 5: Execution

### State Tracking
| Phase | Status | Date | Notes |
|-------|--------|------|-------|
| Define | Complete | [Date] | Primitives approved |
| Generate | Complete | [Date] | Package created |
| Work | In Progress | - | Builder implementing |
| Compare | Pending | - | - |
| Learn | Pending | - | - |
| Next | Pending | - | - |

### Handoff Requirements
[What must happen at each phase transition]

### Compare
[How to verify outcomes were met]

### Learn
[Template for post-execution learning]
```

### Part 6: Boundaries

Scope control derived from Map:

```markdown
## Part 6: Boundaries

### In Scope (Phase 1)
- [Explicit deliverable 1]
- [Explicit deliverable 2]

### Out of Scope
- [Non-deliverable 1]
- [Non-deliverable 2]

### Constraints
- [Technical constraint]
- [Business constraint]
```

### Part 7: Next MOVE

Conditional paths and failure handling:

```markdown
## Part 7: Next MOVE

### If Phase 1 Succeeds
- [Option 1: Expand scope]
- [Option 2: Different project]

### If Phase 1 Fails
[Debugging tree mapping failures to components]
- O1 failed → Fix S1
- O2 failed → Fix S2/S3
- O3 failed → Fix S5
- O4 failed → Fix S6

### Learning Integration
[How to feed learnings back into future MOVEs]
```

---

## Part 4: Validation Gates

MOVE implements multi-layer validation:

### Design-Time Validation (Primitives)

Before generation, validate primitives are complete:

**Primitive Completeness:**
- [ ] All four primitives answered
- [ ] Map has current state, desired state, gap
- [ ] Outcomes are binary (yes/no, not "should be good")
- [ ] Verify specifies evidence, not just criteria
- [ ] Exchange identifies real value, not logistics

**Coherence Check:**
- [ ] Outcomes are achievable from Map's desired state
- [ ] Verify criteria map to Outcome conditions
- [ ] Exchange value justifies the work

### Build-Time Validation (Package)

Before handoff, validate package is complete:

**Specification Coverage:**
- [ ] Every Outcome has at least one specification
- [ ] Every specification has edge cases
- [ ] Every specification has state machine

**Test Coverage:**
- [ ] Every Outcome has test cases
- [ ] Every specification has unit tests
- [ ] Integration tests cover cross-component flows

**Boundary Clarity:**
- [ ] In-scope doesn't contradict out-of-scope
- [ ] Constraints are explicit

### Execution-Time Validation (Delivery)

Before acceptance, validate work is complete:

**Evidence Collection:**
- [ ] All test cases executed
- [ ] Evidence captured for each Outcome
- [ ] Results documented in execution state

**Outcome Verification:**
- [ ] O1 passed: [Evidence]
- [ ] O2 passed: [Evidence]
- [ ] O3 passed: [Evidence]
- [ ] O4 passed: [Evidence]

### Consumer-Driven Validation (Dual Sign-off)

Package is not complete until both parties validate:

**Operator Validation:**
- [ ] I can explain the Map to a non-technical person
- [ ] The Outcome conditions are binary (yes/no, no "mostly works")
- [ ] The Verify criteria produce evidence I can actually check
- [ ] The Exchange represents real value to me
- [ ] I can provide all items in the Configuration Schema

**Builder Validation:**
- [ ] I understand what system state changes (Map)
- [ ] I can implement all Outcome conditions
- [ ] I can produce the evidence specified in Verify
- [ ] The Exchange value is worth the effort
- [ ] All component specifications are technically feasible
- [ ] All dependencies are accessible to me

---

## Part 5: Flow and Checkpoints

### The MOVE Flow

```
Define → Generate → Work → Compare → Learn → Next
```

| Phase | Actor | Action | Artifact |
|-------|-------|--------|----------|
| **Define** | Operator | Answer four primitives | Completed primitives |
| **Generate** | MOVE | Transform primitives to package | 7-part package |
| **Work** | Builder | Implement specifications | Delivered system |
| **Compare** | Both | Verify outcomes against evidence | Verification report |
| **Learn** | Both | Extract insights from execution | Learning document |
| **Next** | Operator | Decide next MOVE | New primitives or close |

### Checkpoints

A checkpoint is a moment where both parties must explicitly agree before proceeding.

| Checkpoint | When | What Gets Verified | Who Verifies | If Fail |
|------------|------|-------------------|--------------|---------|
| **Primitive Approval** | After Define | Primitives are complete and coherent | Operator | Refine primitives |
| **Package Approval** | After Generate | Package is buildable and matches intent | Both | Refine primitives or package |
| **Delivery Acceptance** | After Work | Outcomes are met per evidence | Operator | Rework or negotiate |
| **Value Transfer** | After Compare | Exchange has occurred | Both | Dispute resolution |

### Checkpoint Philosophy

Missing checkpoints cause:
- Drift in understanding
- Misalignment between operator and builder
- Project failure

MOVE enforces explicit agreement at each phase boundary.

---

## Part 6: Output Templates

### Template 1: Component Specification

```markdown
### SN: [Component Name]

**Purpose:** [One sentence from Outcome condition]

**Must do:**
- [Required behavior 1]
- [Required behavior 2]
- [Required behavior 3]

**Inputs:**
| Field | Type | Source | Required |
|-------|------|--------|----------|
| [field_name] | [type] | [where it comes from] | [yes/no] |

**Outputs:**
| Field | Type | Consumer | Format |
|-------|------|----------|--------|
| [field_name] | [type] | [who uses it] | [structure] |

**States:**
1. [State 1] → [State 2] (trigger: [what causes transition])
2. [State 2] → [State 3] (trigger: [what causes transition])

**Edge Cases:**
| Condition | Behavior |
|-----------|----------|
| [Unusual situation 1] | [How system handles it] |
| [Unusual situation 2] | [How system handles it] |
| [Error condition] | [Recovery behavior] |
```

### Template 2: Test Case Matrix

```markdown
| Test ID | Description | Setup | Input | Action | Expected Result |
|---------|-------------|-------|-------|--------|-----------------|
| T1 | [What we're testing] | [Preconditions] | [Data] | [Steps] | [Observable outcome] |
```

### Template 3: Configuration Schema

```yaml
# MOVE Configuration Schema
# Generated from: [Package ID] v[Version]

# === REQUIRED AT DEPLOYMENT ===
# These must be provided before system can operate

service_name:
  parameter: ""  # Description. Example: "value"

# === OPTIONAL ===
# Defaults are applied if not specified

settings:
  parameter: default_value  # Description. Range: [min-max]
```

### Template 4: Outcome-Verification Bridge

```markdown
| Outcome | Condition | Binary Test | Success Criterion | Evidence Source |
|---------|-----------|-------------|-------------------|-----------------|
| O1 | [What exists] | [Yes/No question] | [Specific measurement] | [Log/screenshot/API] |
```

### Template 5: State Tracking Matrix

```markdown
| Phase | Status | Date | Actor | Notes |
|-------|--------|------|-------|-------|
| Define | [pending/in_progress/complete] | [YYYY-MM-DD] | [Who] | [Details] |
```

### Template 6: Edge Case Table

```markdown
| # | Condition | Expected Behavior | Test Case |
|---|-----------|-------------------|-----------|
| 1 | [Unusual input or situation] | [How system responds] | [Reference to test] |
```

---

## Part 7: Worked Example (Don's Intake Tool)

### The Operator's Four Answers

**Map:**
```yaml
map:
  current_state:
    description: "Secretary attends intake meetings, manually takes notes, sends follow-up emails, creates calendar events"
    actors: ["Don (owner)", "Secretary", "Clients"]
    pain_points: ["$30-50/meeting labor cost", "Secretary bottleneck", "Inconsistent follow-up"]
  desired_state:
    description: "Don records meetings himself. System automatically extracts summary, assignee, check-in date, sends emails, creates calendar"
    success_signals: ["No secretary needed", "Follow-up sent within 5 minutes", "Calendar event created automatically"]
  gap:
    blockers: ["No automation exists", "Don isn't technical"]
    constraints: ["Must integrate with existing Google Calendar", "Must use Don's email"]
    dependencies: ["Audio recording capability", "Transcription API", "Email service"]
```

**Outcome:**
```yaml
outcome:
  conditions:
    - id: "O1"
      condition: "Recording interface exists and functions"
      binary_test: "Can Don open UI, start recording, stop recording?"
      evidence: "Screenshot of UI in each state"
    - id: "O2"
      condition: "System produces summary, assignee, check-in date from recording"
      binary_test: "Do extracted fields match recording content?"
      evidence: "Comparison of transcript to extraction output"
    - id: "O3"
      condition: "Email notification sent to assignee"
      binary_test: "Did assignee receive email with correct content?"
      evidence: "SendGrid delivery confirmation + email content"
    - id: "O4"
      condition: "Calendar event created with correct date"
      binary_test: "Does calendar show event on extracted date?"
      evidence: "Google Calendar API response + manual verification"
  completion_rule: "ALL"
```

**Verify:**
```yaml
verify:
  test_scenario:
    description: "Upload 10 meeting recordings (5-15 minutes each) over 2 hours"
    preconditions: ["System deployed", "Configuration complete", "Synthetic staff list loaded"]
    inputs: ["10 audio files with varying content quality"]
    duration: "2 hours"
  success_criteria:
    - criterion: "All recordings transcribed within 2 minutes"
      evidence: "n8n execution logs with timestamps"
      threshold: "<2 minutes per recording"
    - criterion: "All emails delivered within 5 minutes"
      evidence: "SendGrid delivery confirmations"
      threshold: "<5 minutes from recording stop"
    - criterion: "All calendar events created with correct dates"
      evidence: "Google Calendar API responses"
      threshold: "0% date errors"
  failure_criteria:
    - criterion: "Any transcription takes >2 minutes"
      evidence: "Execution log timestamp delta"
    - criterion: "Any email not delivered"
      evidence: "Missing SendGrid confirmation"
    - criterion: "Any calendar date incorrect"
      evidence: "Mismatch between extraction and calendar"
  hard_constraints:
    - constraint: "Total time from recording stop to all outputs: <5 minutes"
      consequence: "System is too slow for practical use"
```

**Exchange:**
```yaml
exchange:
  parties:
    - party: "Don (Operator)"
      gives:
        - item: "$1,500-$2,500 build cost"
          type: "money"
        - item: "Time to test and provide feedback"
          type: "time"
      gets:
        - item: "$300-500/month labor savings"
          type: "money"
        - item: "Independence from secretary for intake"
          type: "capability"
      value: "Payback in 3-5 months, permanent savings thereafter"
    - party: "Builder"
      gives:
        - item: "20-30 hours implementation"
          type: "time"
        - item: "Technical expertise"
          type: "capability"
      gets:
        - item: "$1,500-$2,500 payment"
          type: "money"
        - item: "MOVE protocol validation case"
          type: "asset"
      value: "Fair market rate + portfolio piece"
  completion:
    definition: "All O1-O4 pass verification AND Don confirms time savings"
    observable: "Verification report signed by both parties"
  disputes:
    process: "Outcome-based: if O1-O4 pass, builder has delivered"
    escalation: "MOVE package defines success; reference it in disputes"
```

### What MOVE Generated (Summary)

From these four primitive answers, MOVE generated:

- **6 Component Specifications** (S1-S6) with edge case tables
- **Synthetic Test Data** (10 recordings, staff list)
- **30+ Test Cases** (unit, integration, performance)
- **Configuration Schema** (API keys, email settings)
- **Deployment Checklist** (6 verification steps)
- **State Tracking Matrix** (Define → Next phases)
- **Boundaries** (9 in-scope, 9 out-of-scope items)
- **Economic Analysis** ($0.20/meeting operating cost, 798% 3-year ROI)

**Total:** ~1,100 lines of builder-ready documentation from ~100 lines of operator input.

---

## Part 8: Failure Modes and Recovery

### Failure Mode 1: Primitive Ambiguity

**Scenario:** Operator answers are vague or contradictory.

**Detection:** Design-time validation fails ("Outcome not binary").

**Prevention:**
- Validation rules reject non-binary outcomes
- Examples guide operators toward precision
- MOVE Assistant (interview tool) prompts for specificity

**Recovery:**
- Operator iterates on primitives until validation passes
- Do not generate package from incomplete primitives

### Failure Mode 2: Generation Hallucination

**Scenario:** Generation invents requirements not in primitives.

**Detection:** Operator review finds unrequested features.

**Prevention:**
- Traceability: each specification references its source primitive
- Conservative generation (explicit requirements only)

**Recovery:**
- Operator flags hallucinations
- Regenerate with constraints

### Failure Mode 3: Builder Rejects as Infeasible

**Scenario:** Package looks complete but builder identifies technical impossibility.

**Detection:** Builder validation fails.

**Prevention:**
- Builder validation step before work begins
- Technical feasibility notes in specifications

**Recovery:**
- Builder provides feedback ("X is infeasible because Y")
- Operator refines primitives to realistic scope
- Regenerate package, re-validate

### Failure Mode 4: Verification Gaming

**Scenario:** Builder satisfies criteria technically but violates intent.

**Detection:** Operator review of evidence reveals mismatch.

**Prevention:**
- Verify criteria must be specific and complete
- Multiple evidence points reduce gaming

**Recovery:**
- Operator rejects with specific failure
- Refine Verify criteria for specificity

### Failure Mode 5: Exchange Misalignment

**Scenario:** Economics don't work (build cost > value).

**Detection:** Cost analysis shows negative ROI.

**Prevention:**
- Economic analysis included in package
- Operator sees costs before engaging builder

**Recovery:**
- Operator adjusts scope or accepts economics don't work

---

## Appendix A: Glossary

| Term | Definition |
|------|------------|
| **Operator** | Person with business problem, non-technical, answers primitives |
| **Builder** | Person with technical skills, implements specifications |
| **Primitive** | One of four MOVE inputs (Map, Outcome, Verify, Exchange) |
| **Package** | Complete MOVE output (7-part builder-ready documentation) |
| **Checkpoint** | Moment where both parties must agree before proceeding |
| **Evidence** | Tangible proof that criteria are met (logs, screenshots, metrics) |
| **Binary** | Yes/no, exists/doesn't—no partial states |

## Appendix B: Schema Summary

```yaml
# Complete MOVE Package Schema

metadata:
  package_id: string
  version: string
  created: datetime
  author: string
  supersedes: string | null
  reason: string | null

primitives:
  map:
    current_state: { description, actors[], pain_points[] }
    desired_state: { description, success_signals[] }
    gap: { blockers[], constraints[], dependencies[] }
    context: { systems[], stakeholders[], timeline }
  outcome:
    conditions: [{ id, condition, binary_test, evidence }]
    completion_rule: "ALL" | "ANY"
  verify:
    test_scenario: { description, preconditions[], inputs[], duration }
    success_criteria: [{ criterion, evidence, threshold }]
    failure_criteria: [{ criterion, evidence }]
    hard_constraints: [{ constraint, consequence }]
  exchange:
    parties: [{ party, gives[], gets[], value }]
    completion: { definition, observable }
    disputes: { process, escalation }

generated:
  specifications: [ComponentSpec]
  testing:
    synthetic_data: object
    unit_tests: [TestCase]
    integration_tests: [TestCase]
    performance_tests: [TestCase]
  configuration:
    schema: object
    deployment_checklist: string[]
  execution:
    state_tracking: [StateEntry]
    handoffs: object
  boundaries:
    in_scope: string[]
    out_of_scope: string[]
    constraints: string[]
  next_move:
    success_paths: string[]
    failure_tree: object

validation:
  operator_approved: boolean
  builder_approved: boolean
  timestamp: datetime
```

## Appendix C: MOVE Protocol Lineage

MOVE inherits from and extends:

**SMALL Protocol** (Justyn Clark)
- Minimal primitives philosophy
- Explicit answers to essential questions
- File-based, no servers required
- Failure-aware design

**API Contract Patterns**
- Multi-layer validation
- Consumer-driven testing
- Explicit over implicit
- Versioning with lineage

**Requirements Standards**
- IEEE 830: Verifiability
- INVEST: Human-readable, negotiable
- JTBD: Outcome focus
- Given-When-Then: Executable specifications

**MOVE's Unique Contribution**
- Generative layer (primitives → complete documentation)
- Dual-format (human prose + machine schemas)
- Proportional overhead (scales with project size)
- Non-technical operator input

---

## Document Status

**Version:** 1.0
**Status:** Canonical Specification
**Validation:** Protocol-first (tooling references this document)

**Future Phases:**
- MOVE Skill (PAI integration)
- MOVE Agents (autonomous operation)
- MOVE Linter (automated validation)
- MOVE Registry (package repository)

---

*If a project cannot answer the four MOVE questions explicitly, it is unsafe to build.*
