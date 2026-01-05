# MOVE Map: Complete Map Primitive

Define the Map primitive for: **$CONTEXT**

## Purpose

The Map primitive answers: **"Where are we? Where are we going?"**

It defines the territory the work crosses—establishing context, constraints, and the gap between current and desired states.

## Instructions

### Step 1: Read the Specification

Reference `spec/MOVE-PROTOCOL-v1.0.md` Part 1, Primitive 1 for:
- Complete Map template
- Validation checklist
- Common pitfalls
- Schema structure

### Step 2: Interview for Current State

Ask the user:

1. **What happens today?**
   - Describe the current process, pain, or problem
   - Make it observable (someone could see it happening)

2. **Who's involved?**
   - List all actors/stakeholders in the current state

3. **What's wrong with this?**
   - Identify specific pain points (not vague like "it's inefficient")

**Example Good Answer:**
> "Secretary attends intake meetings, manually takes notes for 30 minutes, sends follow-up emails, creates calendar events. This costs $30-50 per meeting in labor."

**Example Bad Answer:**
> "The process could be more efficient."

### Step 3: Interview for Desired State

Ask the user:

1. **What should happen instead?**
   - Describe the transformed situation
   - Make it observable and specific

2. **How will you know you're there?**
   - List success signals (observable indicators)

**Example Good Answer:**
> "Don records meetings himself. System automatically extracts summary, sends emails within 5 minutes, creates calendar events. No secretary needed for intake."

**Example Bad Answer:**
> "Make the process better."

### Step 4: Interview for Gap

Ask the user:

1. **What prevents the transition from current to desired state?**
   - Specific blockers (not "it's hard")

2. **What can't change?**
   - Technical constraints (must integrate with X)
   - Business constraints (must use Y)

3. **What do you depend on?**
   - External services, APIs, systems
   - People, approvals, resources

**Example Good Answer:**
> "Blockers: No automation exists, Don isn't technical. Constraints: Must integrate with Google Calendar, must use Don's email. Dependencies: Audio recording capability, transcription API, email service."

**Example Bad Answer:**
> "It's technically challenging."

### Step 5: Interview for Context

Ask the user:

1. **What systems already exist?**
   - Current infrastructure, tools, platforms

2. **Who will be affected?**
   - All stakeholders (not just users)

3. **Any time constraints?**
   - Deadlines, seasonal factors

### Step 6: Validate the Map

Check against validation criteria:

- [ ] **Current state is observable** - Someone could watch it happen
- [ ] **Desired state is different from current** - Not vague ("make it better")
- [ ] **Gap identifies specific blockers** - Not generic ("it's hard")
- [ ] **Context specifies constraints and dependencies** - Clear boundaries

If validation fails, ask clarifying questions:
- "Can you make that more specific?"
- "What exactly would someone see happening?"
- "What concrete thing prevents this?"

### Step 7: Structure the YAML

Format the completed Map as YAML:

```yaml
map:
  current_state:
    description: "Observable situation today"
    actors:
      - "Actor 1"
      - "Actor 2"
    pain_points:
      - "Specific pain 1"
      - "Specific pain 2"

  desired_state:
    description: "Observable situation after transformation"
    success_signals:
      - "Observable indicator 1"
      - "Observable indicator 2"

  gap:
    blockers:
      - "Specific blocker 1"
      - "Specific blocker 2"
    constraints:
      - "What can't change 1"
      - "What can't change 2"
    dependencies:
      - "External requirement 1"
      - "External requirement 2"

  context:
    systems:
      - "Existing system 1"
      - "Existing system 2"
    stakeholders:
      - "Stakeholder 1 (role)"
      - "Stakeholder 2 (role)"
    timeline: "Any time constraints or 'none'"
```

### Step 8: Output the Map

Save the completed Map primitive to:
```
packages/$CONTEXT/primitives/map.yaml
```

Or output it for the user to review before saving.

## Common Pitfalls to Avoid

| Pitfall | Problem | Fix |
|---------|---------|-----|
| "Improve efficiency" | Vague, not observable | "Reduce manual processing from 30 min to 0" |
| Missing constraints | Scope creep risk | "Must work with existing CRM" |
| No stakeholders | Unknown dependencies | "Don (owner), Secretary (displaced)" |
| "It's hard" | Not specific | "No transcription API integration exists" |
| "Users want faster" | Subjective | "Current: 30 min, Desired: 0 min" |

## Output Format

When the Map is complete, provide:

```markdown
## Map Primitive: $CONTEXT

### Current State
**Description:** [Observable situation today]

**Actors:**
- [Actor 1]
- [Actor 2]

**Pain Points:**
- [Specific pain 1]
- [Specific pain 2]

### Desired State
**Description:** [Observable situation after]

**Success Signals:**
- [How we know we're there 1]
- [How we know we're there 2]

### Gap
**Blockers:**
- [What prevents transition 1]
- [What prevents transition 2]

**Constraints:**
- [What can't change 1]
- [What can't change 2]

**Dependencies:**
- [External requirement 1]
- [External requirement 2]

### Context
**Systems:**
- [Existing infrastructure 1]
- [Existing infrastructure 2]

**Stakeholders:**
- [Person/role affected 1]
- [Person/role affected 2]

**Timeline:** [Time constraints or "none"]

---

**Validation:** ✅ All criteria passed
**Next Step:** Complete Outcome primitive to define binary success conditions
```

## Notes

- The Map sets boundaries for everything that follows
- Be ruthless about specificity—vague Maps lead to scope creep
- Observable > Subjective (someone could verify it)
- The Map should pass the "explain to a non-technical person" test
- Good Maps prevent 90% of project drift
