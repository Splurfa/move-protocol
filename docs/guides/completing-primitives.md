# How to Complete the Four Primitives

This guide provides practical advice for answering each of the four MOVE primitives effectively. Follow these patterns to create high-quality inputs that generate precise documentation.

## General Principles

Before diving into specific primitives:

1. **Be specific and observable** - Describe what someone could see, measure, or verify
2. **Avoid technical jargon** - You don't need to know implementation details
3. **Focus on outcomes, not activities** - What exists, not what you do
4. **Make constraints explicit** - What can't change is as important as what will change

## Primitive 1: Map

**Purpose:** Define the territory the work crosses.

### Template

```yaml
map:
  current_state:
    description: [What happens today - observable process]
    actors: [Who's involved]
    pain_points: [What's wrong - be specific]
  desired_state:
    description: [What should happen - observable outcome]
    success_signals: [How you know you're there]
  gap:
    blockers: [What prevents transition]
    constraints: [What can't change]
    dependencies: [External requirements]
  context:
    systems: [Existing infrastructure]
    stakeholders: [People affected]
    timeline: [Time constraints if any]
```

### Current State: Do's and Don'ts

**Do:**
- Describe observable behaviors: "Team manually enters data into Excel"
- Include time estimates: "Takes 2-3 hours per week"
- Name specific actors: "Sales team, Finance manager, IT support"

**Don't:**
- Use vague language: "The process is inefficient"
- Skip quantification: "It takes too long"
- Forget to list who's involved

**Example - Good:**
```yaml
current_state:
  description: "Customer support receives 50-100 email inquiries daily. Support reps manually read each email, categorize by topic (billing/technical/sales), and route to appropriate team via email forward. Average time: 2 minutes per inquiry."
  actors: ["Support reps (3 people)", "Billing team", "Technical team", "Sales team"]
  pain_points: ["6-10 hours/week spent on manual routing", "Some emails get miscategorized", "No tracking of routing accuracy"]
```

**Example - Bad:**
```yaml
current_state:
  description: "Email routing is manual and slow"
  actors: ["Support team"]
  pain_points: ["It's frustrating"]
```

### Desired State: Do's and Don'ts

**Do:**
- Describe the observable end result
- Include measurable success signals
- Focus on what exists, not how it's built

**Don't:**
- Prescribe implementation: "Use Python script with IMAP"
- Leave success vague: "Better system"
- Describe activities: "We will categorize emails"

**Example - Good:**
```yaml
desired_state:
  description: "Incoming support emails automatically categorized and routed to correct team within 30 seconds. Support reps verify categorization accuracy weekly."
  success_signals:
    - "Support reps no longer manually read/forward emails"
    - "All emails categorized within 30 seconds of arrival"
    - "Categorization accuracy >90% per weekly review"
```

**Example - Bad:**
```yaml
desired_state:
  description: "Automated email system that works better"
  success_signals: ["Emails are handled faster"]
```

### Gap: Do's and Don'ts

**Do:**
- List specific blockers: "No email parsing capability"
- Make constraints explicit: "Must work with Office 365"
- Identify dependencies: "Needs access to existing CRM"

**Don't:**
- Be vague: "Technical challenges"
- Skip constraints: Assume builder knows what can't change
- Ignore dependencies: Miss critical integrations

**Example - Good:**
```yaml
gap:
  blockers:
    - "No automatic email categorization exists"
    - "No routing rules configured"
  constraints:
    - "Must work with existing Office 365 email"
    - "Cannot change team email addresses"
    - "Must not require support reps to learn new tools"
  dependencies:
    - "Access to Office 365 admin portal"
    - "Read permission on shared support inbox"
```

## Primitive 2: Outcome

**Purpose:** Define binary success conditions.

### Template

```yaml
outcome:
  conditions:
    - id: "O1"
      condition: [What observable thing exists]
      binary_test: [Yes/no question to verify]
      evidence: [Proof method]
    - id: "O2"
      condition: [...]
      binary_test: [...]
      evidence: [...]
  completion_rule: "ALL" # or "ANY"
```

### The Binary Test

This is the most important part. Each outcome must be verifiable with yes/no.

**Do:**
- Make it testable: "Response time <2 seconds"
- Include threshold: "Accuracy >90%"
- Be specific: "Email delivered within 5 minutes"

**Don't:**
- Use subjective criteria: "User should be happy"
- Leave it vague: "System works well"
- Allow partial credit: "Mostly accurate"

**Examples:**

| Bad (Not Binary) | Good (Binary) |
|-----------------|---------------|
| "System is fast" | "API response time <500ms per server log" |
| "Users like it" | "User completes task in <3 clicks" |
| "Data is accurate" | "Extraction matches ground truth in >95% of test cases" |
| "Works correctly" | "All 10 test cases pass without errors" |

### Evidence

Evidence makes verification objective.

**Good Evidence Types:**
- Screenshots with timestamps
- Log files with specific entries
- API responses
- Database query results
- Metrics dashboards
- Before/after comparisons

**Bad Evidence:**
- "User testimonial"
- "Visual inspection"
- "General observation"

**Example - Complete Outcome:**
```yaml
outcome:
  conditions:
    - id: "O1"
      condition: "Email categorization runs automatically on new messages"
      binary_test: "Send test email, does system categorize within 30 seconds without human intervention?"
      evidence: "Email server log showing categorization timestamp + category assigned"

    - id: "O2"
      condition: "Categorization accuracy exceeds 90%"
      binary_test: "Of 100 test emails with known categories, are >90 correctly categorized?"
      evidence: "Comparison table: test email ID | known category | assigned category | match (yes/no)"

    - id: "O3"
      condition: "Emails routed to correct team inbox"
      binary_test: "After categorization, does email appear in target team's inbox?"
      evidence: "Screenshot of team inbox showing routed email + original category"

  completion_rule: "ALL"
```

## Primitive 3: Verify

**Purpose:** Specify how you prove it worked.

### Template

```yaml
verify:
  test_scenario:
    description: [What situation triggers verification]
    preconditions: [What must be true before]
    inputs: [What goes in]
    duration: [How long test runs]
  success_criteria:
    - criterion: [What must happen]
      evidence: [How you prove it]
      threshold: [Quantitative bound]
  failure_criteria:
    - criterion: [What triggers rejection]
      evidence: [How you detect it]
  hard_constraints:
    - constraint: [Absolute limits]
      consequence: [What happens if violated]
```

### Test Scenario

Define a realistic test that proves the system works.

**Do:**
- Use real-world volume: "Process 100 emails over 2 hours"
- Include variety: "Mix of billing, technical, and sales inquiries"
- Specify preconditions: "System deployed, test inbox configured"

**Don't:**
- Use trivial tests: "Send one email"
- Skip variety: All test cases identical
- Assume preconditions: "System works"

**Example:**
```yaml
test_scenario:
  description: "Send 100 test emails (pre-categorized) to support inbox over 2-hour period, mixing billing (40%), technical (35%), and sales (25%) inquiries"
  preconditions:
    - "Email categorization system deployed"
    - "Test inbox configured in Office 365"
    - "100 test emails prepared with known correct categories"
    - "Team inboxes monitored for routing"
  inputs:
    - "100 emails (40 billing, 35 technical, 25 sales)"
    - "Ground truth CSV: email ID, correct category"
  duration: "2 hours for sending + 1 hour for verification"
```

### Success vs. Failure Criteria

Be explicit about both success AND failure.

**Success Criteria - Do's:**
- Map to Outcome conditions
- Include thresholds
- Specify evidence source

**Example:**
```yaml
success_criteria:
  - criterion: "All 100 emails categorized within 30 seconds of arrival"
    evidence: "Email server log timestamps (arrival vs. categorization)"
    threshold: "100% of emails categorized, average time <30s"

  - criterion: "Categorization accuracy ≥90%"
    evidence: "Comparison: ground truth CSV vs. assigned categories"
    threshold: "≥90 out of 100 correct"

  - criterion: "All categorized emails routed to correct team inbox"
    evidence: "Inbox audit: count of emails per team inbox vs. expected"
    threshold: "100% routing accuracy"
```

**Failure Criteria - Don'ts:**
- Don't just say "not success"
- Do specify exact failure conditions

**Example:**
```yaml
failure_criteria:
  - criterion: "Any email not categorized within 5 minutes"
    evidence: "Email server log showing >5 min delta"

  - criterion: "Categorization accuracy <80%"
    evidence: "More than 20 incorrect out of 100"

  - criterion: "Any categorized email not routed within 1 minute"
    evidence: "Email present in inbox but not in team inbox after 1 min"
```

### Hard Constraints

These are deal-breakers.

**Example:**
```yaml
hard_constraints:
  - constraint: "No emails lost during categorization"
    consequence: "Data loss is unacceptable - project fails"

  - constraint: "Categorization must complete even if routing fails"
    consequence: "Manual routing possible, but categorization must be reliable"
```

## Primitive 4: Exchange

**Purpose:** Define value for both parties.

### Template

```yaml
exchange:
  parties:
    - party: [Who]
      gives: [What they contribute]
      gets: [What they receive]
      value: [Why it's worth it]
    - party: [Who]
      gives: [...]
      gets: [...]
      value: [...]
  completion:
    definition: [When value has transferred]
    observable: [How we know]
  disputes:
    process: [How disagreements are resolved]
    escalation: [Who decides if unresolved]
```

### Gives/Gets

**Do:**
- Be specific about value
- Include both tangible and intangible
- Quantify when possible

**Don't:**
- List only logistics: "Delivers by Friday"
- Be one-sided: Only operator benefits
- Skip the "why it matters"

**Example - Operator:**
```yaml
- party: "Company (Operator)"
  gives:
    - item: "$2,500 build cost"
      type: "money"
    - item: "10 hours to test and provide feedback"
      type: "time"
    - item: "Access to Office 365 admin and test emails"
      type: "asset"
  gets:
    - item: "6-10 hours/week saved in manual routing"
      type: "time"
    - item: "Improved categorization accuracy (manual ~85%, target >90%)"
      type: "outcome"
    - item: "Audit trail of categorization decisions"
      type: "capability"
  value: "~$8,000/year labor savings at $50/hr, payback in 3-4 months"
```

**Example - Builder:**
```yaml
- party: "Builder"
  gives:
    - item: "30-40 hours development time"
      type: "time"
    - item: "Email API integration expertise"
      type: "capability"
    - item: "Testing and deployment support"
      type: "time"
  gets:
    - item: "$2,500 payment"
      type: "money"
    - item: "Email automation case study for portfolio"
      type: "asset"
    - item: "Reusable email categorization pattern"
      type: "capability"
  value: "$62-83/hour effective rate + reusable IP"
```

### Completion Definition

When has value actually transferred?

**Do:**
- Tie to Outcome conditions
- Make it observable
- Avoid subjective approval

**Don't:**
- Use vague completion: "When done"
- Make it one-sided: "When operator approves"
- Skip the observation method

**Example:**
```yaml
completion:
  definition: "All O1-O3 pass verification (categorization works, accuracy >90%, routing works) AND operator confirms time savings in first 2 weeks of production use"
  observable: "Verification report with O1-O3 evidence + operator sign-off documenting hours saved"
```

### Dispute Resolution

Be clear about how disagreements are handled.

**Example:**
```yaml
disputes:
  process: "If O1-O3 pass per evidence but operator claims no time savings, review first 2 weeks of production logs to verify categorization ran. If outcomes met per evidence, builder has delivered technical requirements. Business value realization is operator's responsibility after technical delivery."
  escalation: "MOVE package defines technical success criteria. If evidence shows criteria met, technical delivery is complete regardless of satisfaction."
```

## Validation Checklist

Before submitting primitives for generation, check:

### Map
- [ ] Current state is observable (not "things are bad")
- [ ] Desired state is different from current (not "make it better")
- [ ] Gap identifies specific blockers and constraints
- [ ] Context lists all affected systems and people

### Outcome
- [ ] Each condition is binary (yes/no, not "mostly")
- [ ] Each condition has a specific test
- [ ] Evidence is tangible (screenshots, logs, metrics)
- [ ] Conditions together constitute "done"

### Verify
- [ ] Test scenario uses realistic volume and variety
- [ ] Success criteria map to Outcome conditions
- [ ] Failure criteria are explicit
- [ ] Evidence sources are specified

### Exchange
- [ ] Both parties have real stakes (not one-sided)
- [ ] Value is specific (not "better outcomes")
- [ ] Completion is observable (not "when satisfied")
- [ ] Dispute process exists

## Common Mistakes and Fixes

| Mistake | Problem | Fix |
|---------|---------|-----|
| "System should be fast" | Not measurable | "Response time <2 seconds per API log" |
| "Users are happy" | Subjective | "User completes task in <3 clicks" |
| "Delivered by Friday" | Logistics, not value | "$500/month labor savings" |
| "Improve efficiency" | Vague | "Reduce processing time from 30 min to 5 min" |
| "Better UI" | Undefined | "User finds target feature in <2 clicks from home" |
| "High quality" | Subjective | "Passes all 15 test cases with 0 errors" |

## Next Steps

- See a complete worked example: [Don's intake tool](../../packages/don-intake/move-package.md)
- Learn about validation: [Validating Packages](validating-packages.md)
- Understand the concepts: [Four Primitives Explained](../concepts/four-primitives.md)
- Reference schemas: [Primitive Schemas](../reference/primitive-schemas.md)
