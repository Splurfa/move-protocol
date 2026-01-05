# MOVE: Complete Full MOVE Cycle

Complete a full MOVE cycle for: **$INTENT**

## Instructions

Follow these steps to guide the user through a complete MOVE cycle:

### Step 1: Load the MOVE Protocol Specification

Read the canonical specification at `spec/MOVE-PROTOCOL-v1.0.md` to understand:
- The four primitives (Map, Outcome, Verify, Exchange)
- Generation rules for transforming primitives into packages
- Validation requirements at each phase
- The 7-part output structure

### Step 2: Guide Through All Four Primitives

Work with the user to complete each primitive in sequence. Use the individual primitive commands for detailed guidance:

#### 2.1 Map Primitive
Ask the user to define:
- **Current State:** What happens today? (observable situation, actors, pain points)
- **Desired State:** What should happen instead? (observable outcome, success signals)
- **Gap:** What prevents the transition? (blockers, constraints, dependencies)
- **Context:** Who's involved? What systems exist? What can't change?

**Validation:**
- Current state is observable
- Desired state is different from current (not vague like "make it better")
- Gap identifies specific blockers
- Context specifies constraints and dependencies

#### 2.2 Outcome Primitive
For each success condition, ask:
- **Condition:** What observable thing exists when we're done?
- **Binary Test:** How do we verify it's true? (Yes/No only)
- **Evidence:** What proof demonstrates the condition is met?

**Validation:**
- Each condition is binary (exists or doesn't, not "mostly works")
- Each condition is observable
- Each condition has a concrete test method
- Conditions together constitute "done"

#### 2.3 Verify Primitive
Define how to prove the work succeeded:
- **Test Scenario:** What situation triggers verification? (preconditions, inputs, duration)
- **Success Criteria:** What specific evidence demonstrates success? (with thresholds)
- **Failure Criteria:** What specific evidence demonstrates failure?
- **Evidence Collection:** How is proof captured and stored?

**Validation:**
- Evidence is tangible (logs, screenshots, metrics—not opinions)
- Success criteria map to Outcome conditions
- Failure criteria are explicit
- Collection method is feasible

#### 2.4 Exchange Primitive
For each party (operator, builder, etc.), define:
- **Gives:** What does this party contribute? (money, time, assets, capability)
- **Gets:** What does this party receive? (money, outcomes, assets, capability)
- **Value:** Why is this worth it to them?

Then define:
- **Completion:** When has value transferred? (observable moment)
- **Disputes:** How are disagreements resolved?

**Validation:**
- Both parties have real stakes (not one-sided)
- Value is specific (not "better outcomes")
- Completion is observable
- Dispute process exists

### Step 3: Save Primitives

Once all four primitives are complete and validated, save them to:
```
packages/$INTENT/primitives.yaml
```

Use the complete YAML schema from Appendix B of the specification.

### Step 4: Generate the Builder Package

Apply the generation rules from Part 2 of the specification to create:

1. **Part 1: Contract** - The primitives formatted for agreement
2. **Part 2: Specifications** - Component specs derived from Outcomes
3. **Part 3: Testing** - Test framework derived from Verify
4. **Part 4: Configuration** - Config schema from specifications
5. **Part 5: Execution** - State tracking and handoffs
6. **Part 6: Boundaries** - Scope control from Map
7. **Part 7: Next MOVE** - Conditional paths and failure handling

Use the transformation rules:
- **Outcome → Specifications:** Each outcome condition generates a component spec
- **Outcome → Test Cases:** Each outcome generates test cases
- **Map → Boundaries:** Current/desired → in-scope; constraints → out-of-scope
- **Verify → Configuration:** Evidence requirements determine config needs
- **Exchange → Handoffs:** Value transfer points determine handoffs

### Step 5: Run Multi-Layer Validation

Validate the package through all four validation gates:

#### Design-Time Validation (Primitives)
- [ ] All four primitives answered
- [ ] Map has current state, desired state, gap
- [ ] Outcomes are binary (yes/no)
- [ ] Verify specifies evidence, not just criteria
- [ ] Exchange identifies real value, not logistics
- [ ] Coherence: Outcomes achievable from Map, Verify maps to Outcomes, Exchange justifies work

#### Build-Time Validation (Package)
- [ ] Every Outcome has at least one specification
- [ ] Every specification has edge cases
- [ ] Every specification has state machine
- [ ] Every Outcome has test cases
- [ ] Integration tests cover cross-component flows
- [ ] In-scope doesn't contradict out-of-scope

#### Consumer-Driven Validation (Dual Sign-off)
**Operator checklist:**
- [ ] I can explain the Map to a non-technical person
- [ ] The Outcome conditions are binary
- [ ] The Verify criteria produce evidence I can check
- [ ] The Exchange represents real value to me
- [ ] I can provide all items in the Configuration Schema

**Builder checklist:**
- [ ] I understand what system state changes (Map)
- [ ] I can implement all Outcome conditions
- [ ] I can produce the evidence specified in Verify
- [ ] The Exchange value is worth the effort
- [ ] All component specifications are technically feasible
- [ ] All dependencies are accessible to me

### Step 6: Output the Complete Package

Save the final package to:
```
packages/$INTENT/move-package.md
```

Include:
- Metadata (package_id, version, created, author)
- All 7 parts of the package
- Complete validation checklists
- Sign-off section for both parties

### Step 7: Checkpoint for Approval

Present the package to both parties for explicit approval:
- **Operator:** Primitives match intent, package is understandable, value is clear
- **Builder:** Package is buildable, specifications are feasible, dependencies are accessible

Do not proceed to execution until both parties approve.

## Output Format

When the MOVE cycle is complete, provide:

```markdown
## MOVE Package: $INTENT

**Status:** Ready for Approval
**Package Location:** packages/$INTENT/move-package.md
**Primitives Location:** packages/$INTENT/primitives.yaml

### Summary
[Brief description of what was defined]

### Four Primitives (Complete)
✅ Map: Current → Desired state defined
✅ Outcome: [N] binary conditions specified
✅ Verify: Evidence collection defined
✅ Exchange: Value for both parties identified

### Generated Package (7 Parts)
✅ Part 1: Contract
✅ Part 2: [N] Specifications
✅ Part 3: [N] Test Cases
✅ Part 4: Configuration Schema
✅ Part 5: Execution Tracking
✅ Part 6: Boundaries (In/Out of Scope)
✅ Part 7: Next MOVE paths

### Validation Status
Design-Time: ✅ Passed
Build-Time: ✅ Passed
Consumer-Driven: ⏳ Awaiting dual sign-off

### Next Steps
1. Operator reviews and approves primitives and package
2. Builder reviews and confirms feasibility
3. Both parties sign off on Package Approval checkpoint
4. Proceed to Work phase (builder implements specifications)
```

## Notes

- This command orchestrates the entire MOVE flow from Define → Generate
- The operator only needs to answer four questions; MOVE generates the rest
- Validation happens at multiple layers to catch issues early
- No work begins until both parties explicitly approve the package
- If validation fails at any point, refine primitives and regenerate

**Philosophy:** "If a project cannot answer the four MOVE questions explicitly, it is unsafe to build."
