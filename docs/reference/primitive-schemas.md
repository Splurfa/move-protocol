# Primitive YAML Schemas

This reference documents the complete YAML schemas for all four MOVE primitives. Use these schemas when creating primitives programmatically or validating inputs.

## Complete Package Schema

```yaml
# MOVE Package Schema
# Version: 1.0

metadata:
  package_id: string              # Unique identifier (e.g., "don-intake-v1")
  version: string                 # Semantic version (e.g., "1.0.0")
  created: datetime               # ISO 8601 timestamp
  author: string                  # Creator name/identifier
  supersedes: string | null       # Previous package ID if this is an update
  reason: string | null           # Why this version was created

primitives:
  map: [MapSchema]                # See Map Schema below
  outcome: [OutcomeSchema]        # See Outcome Schema below
  verify: [VerifySchema]          # See Verify Schema below
  exchange: [ExchangeSchema]      # See Exchange Schema below

generated:
  specifications: [ComponentSpec] # Generated component specifications
  testing: [TestingSchema]        # Generated test framework
  configuration: [ConfigSchema]   # Generated configuration schema
  execution: [ExecutionSchema]    # Generated execution tracking
  boundaries: [BoundariesSchema]  # Generated scope boundaries
  next_move: [NextMoveSchema]     # Generated conditional paths

validation:
  operator_approved: boolean      # Operator sign-off
  builder_approved: boolean       # Builder sign-off
  timestamp: datetime             # When validated
```

## Map Schema

```yaml
map:
  current_state:
    description: string           # Observable situation today
      # Required: Describe what actually happens now
      # Format: Specific, observable behavior
      # Example: "Team manually enters data into Excel spreadsheet"

    actors: string[]              # Who's involved
      # Required: List all people/systems/roles
      # Format: Specific names or role titles
      # Example: ["Sales team (5 people)", "Finance manager", "CRM system"]

    pain_points: string[]         # What's wrong
      # Required: Specific, measurable problems
      # Format: Quantified when possible
      # Example: ["Takes 2-3 hours per week", "10% error rate"]

  desired_state:
    description: string           # Observable situation after
      # Required: Describe what should happen
      # Format: Observable outcome (not activities)
      # Example: "Data automatically synced to Excel within 5 minutes"

    success_signals: string[]     # How you know you're there
      # Required: Observable indicators
      # Format: Concrete, verifiable signals
      # Example: ["No manual data entry needed", "Sync time <5 minutes"]

  gap:
    blockers: string[]            # What prevents transition
      # Required: Specific obstacles
      # Format: Technical or process barriers
      # Example: ["No API integration", "Manual export required"]

    constraints: string[]         # What can't change
      # Required: Immovable requirements
      # Format: Explicit limitations
      # Example: ["Must use existing Excel format", "Cannot change CRM"]

    dependencies: string[]        # External requirements
      # Required: What's needed from outside
      # Format: Systems, access, resources
      # Example: ["CRM API access", "Excel file permissions"]

  context:
    systems: string[]             # Existing infrastructure
      # Required: All systems involved
      # Format: System names and types
      # Example: ["Salesforce CRM", "Excel 365", "Email (Office 365)"]

    stakeholders: string[]        # People affected
      # Required: Everyone impacted
      # Format: Roles and relationships
      # Example: ["Sales team (users)", "Finance (consumers)", "IT (support)"]

    timeline: string              # Time constraints
      # Optional: Any deadlines or urgency
      # Format: Timeframe description
      # Example: "Would like operational within 6 weeks"
```

## Outcome Schema

```yaml
outcome:
  conditions:
    - id: string                  # Unique identifier
        # Required: Format "O1", "O2", etc.
        # Used for traceability

      condition: string           # What exists
        # Required: Observable state
        # Format: "X exists" or "Y is true"
        # Example: "Recording interface exists and functions"

      binary_test: string         # Yes/no question
        # Required: Must be answerable yes or no
        # Format: Question form
        # Example: "Can user open UI, start recording, stop recording?"

      evidence: string            # Proof method
        # Required: How to verify existence
        # Format: Tangible artifact type
        # Example: "Screenshot of UI in each state (idle, recording, stopped)"

    # Repeat for each outcome condition (typically 3-6 conditions)

  completion_rule: "ALL" | "ANY"  # How conditions combine
    # Required: Defines "done"
    # "ALL" = every condition must be met
    # "ANY" = at least one condition must be met
    # Default: "ALL"
```

## Verify Schema

```yaml
verify:
  test_scenario:
    description: string           # What triggers verification
      # Required: Realistic test situation
      # Format: Scenario description
      # Example: "Upload 10 receipts over 1 hour"

    preconditions: string[]       # What must be true before
      # Required: Setup requirements
      # Format: Checklist of prerequisites
      # Example: ["System deployed", "Test data prepared"]

    inputs: string[]              # What goes in
      # Required: Test data/actions
      # Format: Specific inputs
      # Example: ["10 receipt images (JPEG/PDF)", "Ground truth values"]

    duration: string              # How long test runs
      # Required: Time estimate
      # Format: Duration description
      # Example: "1 hour for upload + 30 min for verification"

  success_criteria:
    - criterion: string           # What must happen
        # Required: Observable success indicator
        # Format: Specific measurement
        # Example: "All emails delivered within 5 minutes"

      evidence: string            # How to prove it
        # Required: Evidence source
        # Format: Where to find proof
        # Example: "SendGrid delivery confirmation logs"

      threshold: string           # Quantitative bound
        # Optional but recommended: Numeric threshold
        # Format: Measurable limit
        # Example: "≥90% accuracy" or "<2 seconds"

    # Repeat for each success criterion (should map to Outcome conditions)

  failure_criteria:
    - criterion: string           # What triggers rejection
        # Required: Observable failure indicator
        # Format: Specific failure condition
        # Example: "Any email not delivered after 3 retry attempts"

      evidence: string            # How to detect it
        # Required: Where failure is visible
        # Format: Error indicator
        # Example: "SendGrid error log entry"

    # Repeat for each failure criterion

  hard_constraints:
    - constraint: string          # Absolute limits
        # Optional: Deal-breaker conditions
        # Format: Non-negotiable requirement
        # Example: "No data loss under any circumstance"

      consequence: string         # What happens if violated
        # Required if constraint exists
        # Format: Impact description
        # Example: "Project fails, immediate rollback required"

    # Repeat for each hard constraint
```

## Exchange Schema

```yaml
exchange:
  parties:
    - party: string               # Who
        # Required: Party identifier
        # Format: Role or name
        # Example: "Company (Operator)" or "Builder"

      gives:
        - item: string            # What they contribute
            # Required: Specific contribution
            # Format: Concrete item
            # Example: "$1,500 build cost"

          type: string            # Category
            # Required: One of: "money", "time", "asset", "capability"
            # Used for value analysis

      gets:
        - item: string            # What they receive
            # Required: Specific benefit
            # Format: Concrete gain
            # Example: "$500/month labor savings"

          type: string            # Category
            # Required: One of: "money", "outcome", "asset", "capability"

      value: string               # Why it's worth it
        # Required: Value justification
        # Format: ROI or benefit explanation
        # Example: "Payback in 3 months, $6K/year savings thereafter"

    # Repeat for each party (typically 2: Operator and Builder)

  completion:
    definition: string            # When value has transferred
      # Required: Observable completion condition
      # Format: Tied to Outcome verification
      # Example: "All O1-O4 pass verification AND operator confirms savings"

    observable: string            # How we know
      # Required: Verification method
      # Format: Evidence of completion
      # Example: "Verification report + operator sign-off"

  disputes:
    process: string               # How disagreements are resolved
      # Required: Resolution mechanism
      # Format: Fair process description
      # Example: "If outcomes pass but value not realized, review evidence"

    escalation: string            # Who decides if unresolved
      # Required: Final arbiter
      # Format: Escalation path
      # Example: "MOVE package defines technical success criteria"
```

## Field Types Reference

| Type | Format | Example |
|------|--------|---------|
| `string` | UTF-8 text | "Any text content" |
| `string[]` | Array of strings | ["Item 1", "Item 2", "Item 3"] |
| `boolean` | true or false | true |
| `datetime` | ISO 8601 | "2026-01-04T14:30:00Z" |
| `enum` | One of specified values | "ALL" or "ANY" |

## Validation Rules

### Map Validation

- [ ] `current_state.description` is non-empty and observable
- [ ] `current_state.actors` has at least one entry
- [ ] `desired_state.description` is different from current state
- [ ] `gap.blockers` identifies specific obstacles
- [ ] `gap.constraints` lists immovable requirements
- [ ] `context.systems` names existing infrastructure

### Outcome Validation

- [ ] At least one condition exists
- [ ] Each `id` is unique (O1, O2, O3, etc.)
- [ ] Each `binary_test` is a yes/no question
- [ ] Each `evidence` specifies tangible proof
- [ ] `completion_rule` is either "ALL" or "ANY"

### Verify Validation

- [ ] `test_scenario.description` uses realistic volume
- [ ] `success_criteria` maps to each Outcome condition
- [ ] Each `threshold` is measurable
- [ ] `failure_criteria` are explicit (not just "not success")
- [ ] `evidence` sources are specified

### Exchange Validation

- [ ] At least two parties exist
- [ ] Each party has both `gives` and `gets`
- [ ] Each `type` is a valid category
- [ ] `completion.definition` ties to Outcome verification
- [ ] `disputes.process` is fair to both parties

## Example: Complete Primitives YAML

```yaml
metadata:
  package_id: "expense-automation-v1"
  version: "1.0.0"
  created: "2026-01-04T10:00:00Z"
  author: "Company Operator"
  supersedes: null
  reason: null

primitives:
  map:
    current_state:
      description: "Team emails expense receipts to accounting. Accounting manually downloads, reads, and enters data into Excel."
      actors: ["Team members (15)", "Accounting team (2)"]
      pain_points: ["2-3 hours/week manual entry", "Email clutter", "Lost receipts"]
    desired_state:
      description: "Team uploads receipts to web form. System extracts data. Accounting reviews and approves with one click."
      success_signals: ["No expense emails", "All receipts in one place", "Auto-populated data"]
    gap:
      blockers: ["No upload form", "No OCR capability", "No approval workflow"]
      constraints: ["Must integrate with existing Excel tracker", "Must work on mobile"]
      dependencies: ["OCR API", "Google Sheets API"]
    context:
      systems: ["Google Sheets", "Dropbox", "Email"]
      stakeholders: ["Team (submitters)", "Accounting (reviewers)", "Finance (auditor)"]
      timeline: "4-6 weeks"

  outcome:
    conditions:
      - id: "O1"
        condition: "Web form exists for receipt upload"
        binary_test: "Can team member navigate to URL, select file, submit?"
        evidence: "Screenshot of form with file selected"
      - id: "O2"
        condition: "System extracts amount, category, date"
        binary_test: "Do extracted fields appear for review?"
        evidence: "Screenshot showing populated extraction fields"
      - id: "O3"
        condition: "Accounting can approve/reject"
        binary_test: "Can accounting see pending receipts and click approve?"
        evidence: "Screenshot of review interface"
      - id: "O4"
        condition: "Approved expenses appear in Google Sheets"
        binary_test: "After approval, does new row appear within 1 minute?"
        evidence: "Before/after screenshots of Sheet"
    completion_rule: "ALL"

  verify:
    test_scenario:
      description: "Upload 10 diverse receipts over 1 hour"
      preconditions: ["System deployed", "Test Sheet connected", "10 receipts prepared"]
      inputs: ["10 receipt images (JPEG/PDF)", "Ground truth values"]
      duration: "1 hour upload + review"
    success_criteria:
      - criterion: "All 10 receipts upload successfully"
        evidence: "Upload confirmations"
        threshold: "100% success rate"
      - criterion: "Extraction accuracy ≥90% on amount"
        evidence: "Comparison table vs ground truth"
        threshold: "9/10 amounts correct within $0.50"
      - criterion: "Approved receipts in Sheet"
        evidence: "Row count increase"
        threshold: "100% of approvals added"
    failure_criteria:
      - criterion: "Any upload fails silently"
        evidence: "No confirmation or error message"
      - criterion: "Extraction accuracy <80%"
        evidence: "More than 2/10 amounts incorrect"
    hard_constraints: []

  exchange:
    parties:
      - party: "Company (Operator)"
        gives:
          - item: "$1,200 build cost"
            type: "money"
          - item: "Time to test"
            type: "time"
        gets:
          - item: "2-3 hours/week saved"
            type: "time"
          - item: "Better audit trail"
            type: "capability"
        value: "~$3,000/year savings, 4-5 month payback"
      - party: "Builder"
        gives:
          - item: "15-20 hours implementation"
            type: "time"
          - item: "OCR expertise"
            type: "capability"
        gets:
          - item: "$1,200 payment"
            type: "money"
          - item: "Portfolio case"
            type: "asset"
        value: "$60-80/hour rate + reusable pattern"
    completion:
      definition: "O1-O4 pass AND operator confirms savings in first month"
      observable: "Verification report + operator sign-off"
    disputes:
      process: "If O1-O4 pass per evidence, builder delivered per agreement"
      escalation: "Package defines technical success"
```

## Using These Schemas

### Manual Creation

Copy the templates above and fill in your values:

1. Start with Map (defines the problem)
2. Define Outcomes (binary success conditions)
3. Specify Verify (how to prove it)
4. Establish Exchange (value for both parties)

### Programmatic Validation

Use these schemas for automated validation:

```bash
# Future MOVE linter usage
move-lint primitives.yaml

# Output
✅ Map: Complete
✅ Outcome: All conditions binary
✅ Verify: Success criteria map to outcomes
✅ Exchange: Both parties have value

PASS: All validations passed
```

### Package Generation

These primitives serve as input to the MOVE generative function:

```
Input: primitives.yaml (150-200 lines)
       ↓
Process: MOVE generation rules
       ↓
Output: Complete package (800-1200 lines)
```

## Next Steps

- See how these schemas are used: [First MOVE Package Tutorial](../getting-started/first-move-package.md)
- Learn to complete primitives: [Completing Primitives Guide](../guides/completing-primitives.md)
- Study what gets generated: [Output Templates](output-templates.md)
- Review complete spec: [MOVE Protocol v1.0](../../spec/MOVE-PROTOCOL-v1.0.md)
