# The Four Primitives: Deep Dive

This document explains the conceptual foundation of MOVE's four primitives: Map, Outcome, Verify, Exchange. Understanding these concepts is key to using MOVE effectively.

## Why Four Primitives?

MOVE inherits the **minimal primitives philosophy** from SMALL Protocol:

> "If a project cannot answer these questions explicitly, it is unsafe to build."

Each primitive addresses a specific failure mode in operator-builder coordination:

| Primitive | Prevents | By Requiring |
|-----------|----------|-------------|
| **Map** | Undefined scope, scope creep | Explicit current/desired states and constraints |
| **Outcome** | Endless iteration, "mostly works" | Binary success conditions |
| **Verify** | Trust-based acceptance | Evidence, not opinions |
| **Exchange** | Misaligned incentives | Value for both parties |

These four are **necessary and sufficient**. Any fewer and critical questions remain unanswered. Any more and overhead increases without proportional benefit.

## Primitive 1: Map

### The Core Question

**Where are we? Where are we going?**

### What It Defines

Map establishes the **territory** the work crosses:

- **Current State** - Observable situation today
- **Desired State** - Observable situation after work completes
- **Gap** - What prevents the transition
- **Context** - Who/what is involved, what can't change

### Why It Matters

Without Map, both parties operate with different mental models:

**Operator thinks:** "Obviously we need to integrate with the CRM."
**Builder thinks:** "They didn't mention CRM, so I'll skip it."

Result: Rework, scope creep, or failure.

Map makes these assumptions **explicit and shared**.

### Conceptual Model

Think of Map as defining a journey:

```
[Current State] ---(Gap)---> [Desired State]
      ^                            ^
      |                            |
   Where you                   Where you're
   are now                       going

Context = The landscape (terrain, weather, companions)
Constraints = What you can't change (budget, timeline, existing systems)
```

### Design Principles

1. **Observable, not emotional** - "Takes 30 minutes" not "It's frustrating"
2. **Specific, not vague** - "Integrate with Salesforce CRM" not "Better integration"
3. **Current reality, not wishful thinking** - Describe what actually happens today
4. **Constraints are explicit** - What CAN'T change is as important as what WILL change

### What Map Generates

From Map, MOVE generates:

- **Part 6: Boundaries** (in-scope vs out-of-scope)
- **Part 1: Contract context** (shared understanding)
- **Cost estimates** (based on gap size)

## Primitive 2: Outcome

### The Core Question

**What exists when we're done?**

### What It Defines

Outcome establishes **binary success conditions**:

- Observable states that either exist or don't
- No partial credit ("mostly works" is not allowed)
- Specific tests to verify each condition
- Evidence that proves existence

### Why It Matters

Without Outcome, "done" is subjective:

**Operator thinks:** "The system should handle common cases."
**Builder thinks:** "It handles the three cases in the spec—I'm done."

Result: Dispute over what constitutes completion.

Outcome makes success **binary and verifiable**.

### The Binary Principle

Each outcome condition must be testable with yes/no:

**Bad:** "System should be fast"
- Not binary: How fast is "fast"?
- Not testable: What measurement?

**Good:** "API response time <500ms per server log"
- Binary: Either <500ms or not
- Testable: Check server log timestamps
- Evidence: Server log entries

### Conceptual Model

Think of Outcomes as checkboxes:

```
Done when ALL of these exist:
☐ Condition 1: [Observable thing]
☐ Condition 2: [Observable thing]
☐ Condition 3: [Observable thing]
☐ Condition 4: [Observable thing]

Each checkbox is binary:
✅ Exists (yes)
❌ Doesn't exist (no)

No partial checkboxes allowed.
```

### Design Principles

1. **Outcomes, not activities** - "Email sent" not "Send email"
2. **Observable existence** - Someone could verify it's there
3. **Binary tests** - Yes/no questions only
4. **Tangible evidence** - Logs, screenshots, metrics—not opinions
5. **Complete definition** - Together, conditions define "done"

### What Outcome Generates

From Outcome, MOVE generates:

- **Part 2: Specifications** (one per outcome condition)
- **Part 3: Test cases** (verify each outcome)
- **Verification criteria** (how to check existence)

## Primitive 3: Verify

### The Core Question

**How do we prove it worked?**

### What It Defines

Verify establishes **evidence requirements**:

- Test scenarios that demonstrate system behavior
- Success criteria with quantitative thresholds
- Failure criteria (what triggers rejection)
- Evidence sources (logs, APIs, metrics)

### Why It Matters

Without Verify, acceptance is trust-based:

**Builder says:** "It works, trust me."
**Operator says:** "How do I know?"

Result: Operator accepts on faith or demands proof builder can't provide.

Verify makes proof **explicit and collectible**.

### Evidence vs. Criteria

Many requirements frameworks specify criteria but not evidence:

**Criteria:** "System should be accurate"
**Evidence:** "Comparison table showing extracted values vs. ground truth, >95% match rate"

MOVE requires **both**: what must be true AND how to prove it's true.

### Conceptual Model

Think of Verify as a **scientific experiment**:

```
Hypothesis: The system meets all Outcome conditions

Test Scenario:
- Setup (preconditions)
- Inputs (realistic test data)
- Duration (how long to run)

Success Criteria:
- What evidence demonstrates success?
- What threshold must be met?

Failure Criteria:
- What evidence demonstrates failure?
- What triggers rejection?

Conclusion:
- Collect evidence
- Compare to criteria
- Accept or reject hypothesis
```

### Design Principles

1. **Realistic scenarios** - Use production-like volume and variety
2. **Measurable criteria** - ">90% accuracy" not "good enough"
3. **Explicit failure** - Define rejection, not just success
4. **Traceable evidence** - Specify which logs, APIs, metrics
5. **Hard constraints** - Identify deal-breakers

### What Verify Generates

From Verify, MOVE generates:

- **Part 3: Testing framework** (unit, integration, performance tests)
- **Part 3: Synthetic test data** (for builder-side testing)
- **Part 4: Configuration** (derived from evidence requirements)
- **Verification templates** (how to document test results)

## Primitive 4: Exchange

### The Core Question

**What value moves between parties?**

### What It Defines

Exchange establishes **real stakes for both sides**:

- What each party contributes (gives)
- What each party receives (gets)
- Why it's worth it to each party (value)
- When value has transferred (completion)
- How disputes are resolved

### Why It Matters

Without Exchange, incentives are misaligned:

**Operator focus:** "Deliver fast and cheap"
**Builder focus:** "Get paid, minimize effort"

Result: Operator wants infinite revisions, builder wants to close quickly, conflict ensues.

Exchange makes value **explicit and mutual**.

### Value vs. Logistics

Many contracts focus on logistics (when, where, how) rather than value (what, why):

**Logistics:** "Builder delivers by March 15"
- When: Deadline specified
- Value: Unclear—why does that date matter?

**Value:** "Operator saves $500/month in labor, payback in 4 months"
- What: Labor savings quantified
- Why: ROI justifies investment

MOVE requires **value**: what each party actually gains.

### Conceptual Model

Think of Exchange as a **value equation**:

```
Operator:
  Gives: [Money, Time, Access]
  Gets: [Capability, Savings, Outcomes]
  Value = (Gets - Gives) > 0

Builder:
  Gives: [Time, Expertise, Support]
  Gets: [Money, Portfolio, IP]
  Value = (Gets - Gives) > 0

Mutual Benefit: Both equations positive
```

### Completion Is Observable

Completion is NOT subjective approval:

**Bad:** "When operator is satisfied"
- Subjective: What makes them satisfied?
- Undefined: No way to know when to stop

**Good:** "When O1-O4 pass verification AND operator confirms time savings in first month"
- Observable: Verification report exists
- Measurable: Time savings documented
- Fair: Based on evidence, not feelings

### Design Principles

1. **Both parties benefit** - Not one-sided
2. **Specific value** - "$500/month savings" not "better outcomes"
3. **Observable completion** - Tied to Outcome verification
4. **Fair disputes** - Process defined before work begins
5. **Real stakes** - Not just logistics

### What Exchange Generates

From Exchange, MOVE generates:

- **Part 1: Contract stakes** (value for each party)
- **Part 5: Handoffs** (when value transfers)
- **Part 7: Next MOVE** (conditional paths based on outcomes)
- **Cost analysis** (build cost, operating cost, ROI)

## How Primitives Work Together

The four primitives form a **coherent system**:

```
MAP defines the problem space
  ↓
OUTCOME defines success conditions
  ↓
VERIFY defines proof requirements
  ↓
EXCHANGE defines value exchange

Together they answer:
1. What are we building? (Map)
2. How do we know it's done? (Outcome)
3. How do we prove it worked? (Verify)
4. Why is it worth doing? (Exchange)
```

### Coherence Requirements

Primitives must be consistent:

- **Outcomes must be achievable** from Map's desired state
- **Verify must test** every Outcome condition
- **Exchange value must justify** the work scope
- **Map constraints** must not contradict Outcomes

**Example Incoherence:**
- Map: "Must work with Office 365"
- Outcome: "Integrates with Gmail"
- **Problem:** Constraint violated by outcome

## Generative Power

From these four inputs (~100-200 lines), MOVE generates:

- 4-6 **component specifications** with edge cases
- 10-30 **test cases** (unit, integration, performance)
- **Configuration schema** with required/optional parameters
- **Deployment checklist** with verification steps
- **Boundaries** (in-scope vs out-of-scope)
- **Cost analysis** (build, operate, ROI)
- **Debugging tree** (failure → fix mapping)

**Total:** 800-1,200 lines of builder-ready documentation.

The primitives contain **just enough information** for generation but **not so much** that operators need technical expertise.

## Comparison to Other Frameworks

### IEEE 830 (Software Requirements)

**Similarities:**
- Emphasizes verifiability (like Verify)
- Requires completeness (like Outcome)

**Differences:**
- IEEE 830 is technical (written by engineers)
- MOVE is operator-facing (non-technical)
- IEEE 830 is prescriptive (how to build)
- MOVE is generative (what to build)

### INVEST (User Stories)

**Similarities:**
- Independent, Negotiable (like Exchange)
- Valuable (like Exchange value)
- Testable (like Verify)

**Differences:**
- INVEST is activity-focused ("As a user, I want...")
- MOVE is outcome-focused ("What exists when done?")
- INVEST stories are many small pieces
- MOVE primitives are four complete answers

### JTBD (Jobs to Be Done)

**Similarities:**
- Focus on outcomes over features
- Understand context and constraints

**Differences:**
- JTBD is discovery (understand the job)
- MOVE is specification (define the solution)
- JTBD informs Map and Outcome
- MOVE generates complete documentation

## When to Use Each Primitive

### Use Map When...

- Defining project scope
- Identifying constraints
- Understanding stakeholders
- Documenting current state

### Use Outcome When...

- Defining "done"
- Creating acceptance criteria
- Preventing scope creep
- Establishing binary success

### Use Verify When...

- Specifying proof requirements
- Designing test strategy
- Collecting evidence
- Preventing trust-based acceptance

### Use Exchange When...

- Aligning incentives
- Calculating ROI
- Defining completion
- Resolving disputes

## Common Misconceptions

### "I need more than four primitives"

No—you need to answer the four questions **completely**. The issue is usually incomplete answers, not missing primitives.

### "This is just another requirements template"

No—MOVE is **generative**. Requirements templates produce requirements. MOVE produces specifications, tests, configuration, costs, and boundaries.

### "Operators can't answer technical questions"

Correct—which is why MOVE asks **business questions**: Where are we? What exists when done? How prove it? What value moves?

### "Four primitives can't capture everything"

They capture what's **necessary for coordination**. Implementation details are the builder's domain, informed by the primitives.

## Next Steps

- Try creating your first package: [First MOVE Package Tutorial](../getting-started/first-move-package.md)
- Learn how to answer primitives effectively: [Completing Primitives Guide](../guides/completing-primitives.md)
- See a complete example: [Don's Intake Tool](../../packages/don-intake/move-package.md)
- Review technical schemas: [Primitive Schemas Reference](../reference/primitive-schemas.md)
