# MOVE Exchange: Complete Exchange Primitive

Define the Exchange primitive for: **$VALUE**

## Purpose

The Exchange primitive answers: **"What value moves between parties?"**

It defines real stakes for both sides—not logistics, but what each party actually gains and contributes.

## Instructions

### Step 1: Read the Specification

Reference `spec/MOVE-PROTOCOL-v1.0.md` Part 1, Primitive 4 for:
- Complete Exchange template
- Validation checklist
- Common pitfalls
- Schema structure

### Step 2: Identify All Parties

Ask the user:

**"Who are the parties involved in this exchange?"**

Common parties:
- **Operator** - Person with the business problem
- **Builder** - Person implementing the solution
- **End Users** - People who will use the system
- **Stakeholders** - Others affected (management, customers, etc.)

Note: Most exchanges have at least 2 parties (Operator and Builder).

### Step 3: Define What Each Party GIVES

For each party, ask:

**"What does [party] contribute to make this happen?"**

Categories:
- **Money** - Cash payment, budget allocation
- **Time** - Hours spent, availability, feedback
- **Assets** - Data, systems, access
- **Capability** - Expertise, skills, knowledge

**Example Good Answers:**
```yaml
Operator gives:
  - item: "$1,500-$2,500 build cost"
    type: "money"
  - item: "Time to test and provide feedback"
    type: "time"

Builder gives:
  - item: "20-30 hours implementation"
    type: "time"
  - item: "Technical expertise"
    type: "capability"
```

**Example Bad Answers:**
```yaml
Operator gives:
  - item: "Support"  # Too vague
  - item: "Whatever is needed"  # Not specific
```

### Step 4: Define What Each Party GETS

For each party, ask:

**"What does [party] receive when this is done?"**

Categories:
- **Money** - Payment, cost savings
- **Outcome** - Capability gained, problem solved
- **Asset** - Intellectual property, portfolio piece
- **Capability** - New skill, independence

**Example Good Answers:**
```yaml
Operator gets:
  - item: "$300-500/month labor savings"
    type: "money"
  - item: "Independence from secretary for intake"
    type: "capability"

Builder gets:
  - item: "$1,500-$2,500 payment"
    type: "money"
  - item: "MOVE protocol validation case"
    type: "asset"
```

**Example Bad Answers:**
```yaml
Operator gets:
  - item: "Better system"  # Too vague
  - item: "Satisfaction"  # Not tangible
```

### Step 5: Define Why It's Worth It

For each party, ask:

**"Why is this exchange valuable to [party]?"**

This is the ROI/justification statement. Must be specific and quantifiable when possible.

**Example Good Answers:**
> "Payback in 3-5 months, permanent savings thereafter"
> "Fair market rate + portfolio piece for similar projects"
> "Reduces daily stress and enables business growth"

**Example Bad Answers:**
> "It's a good deal"
> "Seems fair"
> "Everyone wins"

### Step 6: Define Completion

Ask the user:

**"When has value actually transferred? What observable moment marks completion?"**

Requirements:
- **Observable** - Both parties can see it happened
- **Specific** - Not "when they're satisfied"
- **Verifiable** - References Outcomes or evidence

**Example Good Completion:**
```yaml
completion:
  definition: "All O1-O4 pass verification AND Don confirms time savings"
  observable: "Verification report signed by both parties"
```

**Example Bad Completion:**
```yaml
completion:
  definition: "When client approves"  # Subjective
  observable: "Client says it's good"  # Not verifiable
```

### Step 7: Define Dispute Resolution

Ask the user:

**"If there's disagreement about whether value was delivered, how is it resolved?"**

Define:
1. **Process** - How disputes are handled
2. **Escalation** - Who decides if unresolved

**Example Good Dispute Process:**
```yaml
disputes:
  process: "Outcome-based: if O1-O4 pass verification, builder has delivered. If outcomes fail, reference failure tree to identify responsibility."
  escalation: "MOVE package defines success; third-party mediator references it"
```

**Example Bad Dispute Process:**
```yaml
disputes:
  process: "Talk it out"  # No structure
  escalation: "Decide later"  # No clarity
```

### Step 8: Validate the Exchange

Check against validation criteria:

- [ ] **Both parties have real stakes** - Not one-sided
- [ ] **Value is specific** - Not "better outcomes"
- [ ] **Completion is observable** - Not "when they're satisfied"
- [ ] **Dispute process exists** - Not "hope we agree"

If validation fails, ask:
- "What does [party] actually get out of this?"
- "How would you prove value was delivered?"
- "What happens if you disagree?"

### Step 9: Check for Asymmetry

Verify the exchange is balanced:

**Warning signs of asymmetry:**
- One party gives money/time but gets vague "satisfaction"
- No concrete value for builder beyond payment
- Operator value unclear or unmeasurable
- No stakes for one party (no consequences)

**Good balance indicators:**
- Both parties can explain their ROI
- Completion is tied to Outcomes (not opinion)
- Disputes have objective resolution path
- Value justifies effort for both sides

### Step 10: Structure the YAML

Format the completed Exchange as YAML:

```yaml
exchange:
  parties:
    - party: "Party Name (Role)"
      gives:
        - item: "Specific contribution"
          type: "money" | "time" | "asset" | "capability"
        - item: "Specific contribution"
          type: "money" | "time" | "asset" | "capability"
      gets:
        - item: "Specific benefit"
          type: "money" | "outcome" | "asset" | "capability"
        - item: "Specific benefit"
          type: "money" | "outcome" | "asset" | "capability"
      value: "Why this exchange is worth it to them"

    - party: "Party Name (Role)"
      gives:
        - item: "Specific contribution"
          type: "money" | "time" | "asset" | "capability"
      gets:
        - item: "Specific benefit"
          type: "money" | "outcome" | "asset" | "capability"
      value: "Why this exchange is worth it to them"

  completion:
    definition: "Observable moment when value has transferred"
    observable: "How both parties know it's complete"

  disputes:
    process: "How disagreements are resolved"
    escalation: "Who decides if parties can't agree"
```

### Step 11: Output the Exchange

Save the completed Exchange primitive to:
```
packages/$VALUE/primitives/exchange.yaml
```

Or output it for the user to review before saving.

## Common Pitfalls to Avoid

| Pitfall | Problem | Fix |
|---------|---------|-----|
| "Deliver by Friday" | Logistics, not value | "$500/month labor savings" |
| One-sided value | Misaligned incentives | "Builder gets portfolio piece" |
| "When client approves" | Subjective completion | "When all O1-O4 pass verification" |
| Vague benefits | Unmeasurable | "3-5 month payback period" |
| No dispute process | Conflict inevitable | "Reference Outcome verification" |

## Output Format

When the Exchange is complete, provide:

```markdown
## Exchange Primitive: $VALUE

### Parties and Value Flow

#### Party 1: [Name/Role]
**Gives:**
- [Contribution 1] (type: money/time/asset/capability)
- [Contribution 2]

**Gets:**
- [Benefit 1] (type: money/outcome/asset/capability)
- [Benefit 2]

**Value:** [Why this is worth it to them]

#### Party 2: [Name/Role]
**Gives:**
- [Contribution 1]
- [Contribution 2]

**Gets:**
- [Benefit 1]
- [Benefit 2]

**Value:** [Why this is worth it to them]

### Completion

**Definition:** [Observable moment when value has transferred]

**Observable:** [How both parties know it's complete]

### Disputes

**Process:** [How disagreements are resolved]

**Escalation:** [Who decides if parties can't agree]

### Balance Check
✅ Both parties have real stakes
✅ Value is specific and measurable
✅ Completion is observable (not subjective)
✅ Dispute process is defined

---

**Validation:** ✅ All criteria passed
**Next Step:** Generate complete MOVE package from all four primitives
```

## Notes

- Exchange is about **value**, not logistics (when/how delivery happens)
- Both parties must have **real stakes**—something to gain and contribute
- Completion should reference **Outcomes** (O1-O4), not subjective approval
- Dispute resolution must be **objective**—reference MOVE package for truth
- If economics don't work for either party, project should not proceed
- Good exchanges align incentives: success for one = success for both
