# MOVE Verify: Complete Verify Primitive

Define the Verify primitive for: **$CRITERIA**

## Purpose

The Verify primitive answers: **"How do we prove it worked?"**

It specifies evidence collection methods—not just criteria, but tangible artifacts, measurements, and observations that constitute proof.

## Instructions

### Step 1: Read the Specification

Reference `spec/MOVE-PROTOCOL-v1.0.md` Part 1, Primitive 3 for:
- Complete Verify template
- Validation checklist
- Common pitfalls
- Schema structure

### Step 2: Define Test Scenario

Ask the user:

**"What situation will we use to verify the system works?"**

Define:
1. **Description** - What triggers the test?
2. **Preconditions** - What must be true before testing?
3. **Inputs** - What data/actions go into the test?
4. **Duration** - How long does the test run?

**Example Good Scenario:**
> "Upload 10 meeting recordings (5-15 minutes each) over 2 hours. Preconditions: System deployed, configuration complete, synthetic staff list loaded. Inputs: 10 audio files with varying content quality."

**Example Bad Scenario:**
> "Test it and see if it works."

### Step 3: Define Success Criteria

For each success criterion, ask:

**"What specific evidence demonstrates success?"**

Each criterion must include:
- **Criterion** - What must happen (observable)
- **Evidence** - How we prove it (tangible)
- **Threshold** - Quantitative bound (if applicable)

Criteria must:
- **Map to Outcomes** - Each Outcome should have success criteria
- **Be measurable** - Numbers, logs, timestamps (not "feels good")
- **Be specific** - Clear pass/fail boundary

**Example Good Criteria:**
```yaml
- criterion: "All recordings transcribed within 2 minutes"
  evidence: "n8n execution logs with timestamps"
  threshold: "<2 minutes per recording"

- criterion: "All emails delivered within 5 minutes"
  evidence: "SendGrid delivery confirmations"
  threshold: "<5 minutes from recording stop"

- criterion: "All calendar events created with correct dates"
  evidence: "Google Calendar API responses"
  threshold: "0% date errors"
```

**Example Bad Criteria:**
```yaml
- criterion: "Should work well"
  evidence: "User opinion"
  threshold: "Good enough"
```

### Step 4: Define Failure Criteria

Ask the user:

**"What specific evidence demonstrates FAILURE?"**

Failure criteria are NOT just "opposite of success"—they define:
- **Rejection boundaries** - When to stop and fix
- **Detection methods** - How we catch failures
- **Explicit thresholds** - No ambiguity

**Example Good Failure Criteria:**
```yaml
- criterion: "Any transcription takes >2 minutes"
  evidence: "Execution log timestamp delta"

- criterion: "Any email not delivered"
  evidence: "Missing SendGrid confirmation"

- criterion: "Any calendar date incorrect"
  evidence: "Mismatch between extraction and calendar"
```

**Example Bad Failure Criteria:**
```yaml
- criterion: "Doesn't work right"
  evidence: "User complaints"
```

### Step 5: Define Hard Constraints

Ask the user:

**"Are there absolute limits that, if violated, make the system unusable?"**

Hard constraints define:
- **Constraint** - Absolute limit or requirement
- **Consequence** - What happens if violated

**Example Good Constraints:**
```yaml
- constraint: "Total time from recording stop to all outputs: <5 minutes"
  consequence: "System is too slow for practical use"

- constraint: "No data loss under any condition"
  consequence: "Critical business risk, cannot deploy"

- constraint: "API costs must stay under $50/month"
  consequence: "Economics don't work, project fails"
```

### Step 6: Validate the Verify Primitive

Check against validation criteria:

- [ ] **Evidence is tangible** - Logs, screenshots, metrics (not opinions)
- [ ] **Success criteria map to Outcome conditions** - Each O1-ON covered
- [ ] **Failure criteria are explicit** - Not just "not success"
- [ ] **Collection method is feasible** - Can actually be captured

If validation fails, ask:
- "What specific log/file/metric proves this?"
- "Which Outcome condition does this verify?"
- "How would someone detect this failure?"

### Step 7: Map to Outcomes

Verify that each Outcome condition has verification criteria:

```
O1: "Recording interface exists"
  ↓
Success: "Can open UI, start/stop recording"
Evidence: "Screenshot of each state"

O2: "Summary extracted"
  ↓
Success: "Extracted fields match transcript"
Evidence: "Comparison log"

O3: "Email sent"
  ↓
Success: "Email delivered within 5 minutes"
Evidence: "SendGrid confirmation"

O4: "Calendar created"
  ↓
Success: "Event exists with correct date"
Evidence: "Calendar API response"
```

### Step 8: Structure the YAML

Format the completed Verify as YAML:

```yaml
verify:
  test_scenario:
    description: "What situation triggers verification"
    preconditions:
      - "What must be true before testing"
      - "Precondition 2"
    inputs:
      - "What data/actions go into test"
      - "Input 2"
    duration: "How long test runs"

  success_criteria:
    - criterion: "Observable success condition"
      evidence: "Tangible proof method"
      threshold: "Quantitative bound (if applicable)"

    - criterion: "Observable success condition"
      evidence: "Tangible proof method"
      threshold: "Quantitative bound (if applicable)"

  failure_criteria:
    - criterion: "Observable failure condition"
      evidence: "How we detect it"

    - criterion: "Observable failure condition"
      evidence: "How we detect it"

  hard_constraints:
    - constraint: "Absolute limit or requirement"
      consequence: "What happens if violated"

    - constraint: "Absolute limit or requirement"
      consequence: "What happens if violated"
```

### Step 9: Output the Verify

Save the completed Verify primitive to:
```
packages/$CRITERIA/primitives/verify.yaml
```

Or output it for the user to review before saving.

## Common Pitfalls to Avoid

| Pitfall | Problem | Fix |
|---------|---------|-----|
| "Should work well" | No measurement | "Execution log shows <2s response" |
| Missing failure criteria | No rejection boundary | "If >5% error rate, FAIL" |
| Untraceable evidence | Can't prove it happened | "Screenshot with timestamp" |
| "User approves it" | Subjective | "All test cases pass (T1-T10)" |
| No thresholds | Ambiguous | "Response time <2 seconds" |

## Output Format

When the Verify is complete, provide:

```markdown
## Verify Primitive: $CRITERIA

### Test Scenario
**Description:** [What situation triggers verification]

**Preconditions:**
- [What must be true before]
- [Precondition 2]

**Inputs:**
- [Test data/actions]
- [Input 2]

**Duration:** [How long test runs]

### Success Criteria

| Criterion | Evidence | Threshold |
|-----------|----------|-----------|
| [What must happen] | [Proof method] | [Quantitative bound] |
| [What must happen] | [Proof method] | [Quantitative bound] |

### Failure Criteria

| Criterion | Evidence |
|-----------|----------|
| [What triggers rejection] | [How we detect it] |
| [What triggers rejection] | [How we detect it] |

### Hard Constraints

| Constraint | Consequence |
|------------|-------------|
| [Absolute limit] | [What happens if violated] |
| [Absolute limit] | [What happens if violated] |

### Outcome-Verification Mapping

| Outcome | Success Criterion | Evidence Source |
|---------|-------------------|-----------------|
| O1 | [Specific measurement] | [Log/screenshot/API] |
| O2 | [Specific measurement] | [Log/screenshot/API] |
| O3 | [Specific measurement] | [Log/screenshot/API] |

---

**Validation:** ✅ All criteria passed
**Next Step:** Complete Exchange primitive to define value transfer
```

## Notes

- Verify is about **evidence**, not just criteria
- Every Outcome needs corresponding success criteria
- Failure criteria prevent "close enough" acceptance
- Hard constraints define absolute deal-breakers
- If you can't measure it, you can't verify it
- Evidence must be **tangible**: logs, screenshots, metrics (not opinions)
