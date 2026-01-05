# MOVE Outcome: Complete Outcome Primitive

Define the Outcome primitive for: **$GOALS**

## Purpose

The Outcome primitive answers: **"What exists when we're done?"**

It defines binary conditions for success—not activities, but observable states that either exist or don't.

## Instructions

### Step 1: Read the Specification

Reference `spec/MOVE-PROTOCOL-v1.0.md` Part 1, Primitive 2 for:
- Complete Outcome template
- Validation checklist
- Common pitfalls
- Schema structure

### Step 2: Identify Outcome Conditions

Ask the user:

**"What observable things must exist for this to be considered done?"**

For each condition, enforce these rules:
- **Observable** - Someone could verify it exists
- **Binary** - It either exists or doesn't (no "mostly works")
- **State-based** - Describes what IS, not what happens
- **Specific** - Clear enough to test

**Example Good Answers:**
> "Recording interface exists and functions"
> "Email notification sent to assignee"
> "Calendar event created with correct date"
> "System produces summary from recording"

**Example Bad Answers:**
> "System should be fast" (not binary)
> "Users are satisfied" (not observable)
> "Works correctly" (undefined)
> "Process runs smoothly" (vague)

### Step 3: Define Binary Tests

For each condition, ask:

**"How do we verify this is true with a yes/no answer?"**

The test must be:
- **Binary** - Yes or no, no partial credit
- **Executable** - Someone could actually perform it
- **Unambiguous** - No interpretation needed

**Example Good Tests:**
> "Can Don open UI, start recording, stop recording? YES/NO"
> "Did assignee receive email with correct content? YES/NO"
> "Does calendar show event on extracted date? YES/NO"
> "Do extracted fields match recording content? YES/NO"

**Example Bad Tests:**
> "Is the system fast enough?" (subjective)
> "Does it work well?" (undefined)
> "Is performance acceptable?" (no threshold)

### Step 4: Specify Evidence

For each condition, ask:

**"What proof demonstrates this condition is met?"**

Evidence must be:
- **Tangible** - Logs, screenshots, metrics (not opinions)
- **Collectible** - Can actually be captured
- **Verifiable** - Third party could check it

**Example Good Evidence:**
> "Screenshot of UI in each state (idle, recording, stopped)"
> "SendGrid delivery confirmation + email content"
> "Google Calendar API response + manual verification"
> "Comparison of transcript to extraction output"

**Example Bad Evidence:**
> "User feels good about it" (not tangible)
> "System seems to work" (not verifiable)
> "Should be in the database" (not specific)

### Step 5: Build the Outcome Table

Create a table with all conditions:

| ID | Condition | Binary Test | Evidence |
|----|-----------|-------------|----------|
| O1 | [What exists] | [Yes/No question] | [Proof method] |
| O2 | [What exists] | [Yes/No question] | [Proof method] |
| O3 | [What exists] | [Yes/No question] | [Proof method] |

### Step 6: Define Completion Rule

Ask the user:

**"Must ALL conditions be met, or just ANY one?"**

- **ALL** - Most common; every condition must pass
- **ANY** - Rare; any one condition passing is sufficient

Default to "ALL" unless explicitly stated otherwise.

### Step 7: Validate the Outcomes

Check against validation criteria:

- [ ] **Each condition is binary** - Exists or doesn't, not "mostly works"
- [ ] **Each condition is observable** - Someone could verify it
- [ ] **Each condition has a test** - Not "user should be happy"
- [ ] **Conditions together constitute "done"** - Nothing missing

If validation fails, ask:
- "Can you make that yes/no instead of 'better'?"
- "How would someone verify that?"
- "What specific proof would demonstrate this?"

### Step 8: Map to Specifications

Note which specifications will be generated from each outcome:

```
O1: "Recording interface exists" → S1: Recording UI Specification
O2: "Summary extracted" → S2: Extraction Specification
O3: "Email sent" → S3: Email Dispatch Specification
O4: "Calendar created" → S4: Calendar Integration Specification
```

This preview helps the user understand what will be built.

### Step 9: Structure the YAML

Format the completed Outcome as YAML:

```yaml
outcome:
  conditions:
    - id: "O1"
      condition: "Observable thing that exists"
      binary_test: "Yes/no verification question"
      evidence: "Tangible proof method"

    - id: "O2"
      condition: "Observable thing that exists"
      binary_test: "Yes/no verification question"
      evidence: "Tangible proof method"

    - id: "O3"
      condition: "Observable thing that exists"
      binary_test: "Yes/no verification question"
      evidence: "Tangible proof method"

  completion_rule: "ALL"  # or "ANY"
```

### Step 10: Output the Outcome

Save the completed Outcome primitive to:
```
packages/$GOALS/primitives/outcome.yaml
```

Or output it for the user to review before saving.

## Common Pitfalls to Avoid

| Pitfall | Problem | Fix |
|---------|---------|-----|
| "System should be fast" | Not measurable | "Response time <2 seconds" |
| "Users are satisfied" | Subjective | "User completes task in <3 clicks" |
| "Works correctly" | Undefined | "Passes test cases T1-T10" |
| "Mostly complete" | Not binary | "All 5 fields populated" |
| "Better than before" | No threshold | "Processing time reduced from 30min to 0" |

## Output Format

When the Outcome is complete, provide:

```markdown
## Outcome Primitive: $GOALS

### Conditions

| ID | Condition | Binary Test | Evidence |
|----|-----------|-------------|----------|
| O1 | [Observable state] | [Yes/No question] | [Proof method] |
| O2 | [Observable state] | [Yes/No question] | [Proof method] |
| O3 | [Observable state] | [Yes/No question] | [Proof method] |
| O4 | [Observable state] | [Yes/No question] | [Proof method] |

**Completion Rule:** ALL conditions must pass

### Generated Specifications (Preview)
- O1 → S1: [Component name]
- O2 → S2: [Component name]
- O3 → S3: [Component name]
- O4 → S4: [Component name]

### Generated Test Cases (Preview)
- O1 → T1: [Test description]
- O2 → T2: [Test description]
- O3 → T3: [Test description]
- O4 → T4: [Test description]

---

**Validation:** ✅ All criteria passed
**Next Step:** Complete Verify primitive to define evidence collection methods
```

## Notes

- Outcomes must be **binary** (yes/no, exists/doesn't)—this is non-negotiable
- Focus on **states** (what exists) not **processes** (what happens)
- Each outcome generates specifications and tests automatically
- Good outcomes prevent "it's 90% done" syndrome
- If you can't verify it with yes/no, it's not an outcome
