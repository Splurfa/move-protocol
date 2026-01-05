# Your First MOVE Package

This tutorial walks you through creating your first MOVE package from scratch. You'll answer four questions and see what MOVE generates.

**Time:** 30-45 minutes
**Prerequisites:** None - this is for complete beginners
**What you'll learn:** How to answer the four primitives and understand the generated output

## What You're Building

Let's create a simple package for a real scenario: **automated expense report processing**.

**Current situation:** Team members email expense receipts to accounting, who manually enters them into a spreadsheet.

**Desired situation:** Team members upload receipts to a simple web form, system extracts amount/category/date, accounting reviews and approves.

This is the kind of $500-$2,000 project MOVE is designed for.

## Step 1: Answer Map

Map answers two questions: **Where are we? Where are we going?**

### Current State

Describe what happens today. Be specific and observable:

```yaml
current_state:
  description: "Team members email expense receipts (photos/PDFs) to accounting@company.com. Accounting team manually downloads attachments, reads receipts, enters amount/category/date into Google Sheets, files receipts in Dropbox."
  actors:
    - "Team members (15 people)"
    - "Accounting team (2 people)"
  pain_points:
    - "Accounting spends 2-3 hours/week on manual data entry"
    - "Email inbox gets cluttered with receipts"
    - "No tracking of submitted vs. processed receipts"
    - "Receipt images sometimes get lost in email"
```

**Key principle:** Describe the *observable behavior*, not the feelings. "Accounting spends 2-3 hours/week" is better than "It's frustrating."

### Desired State

Describe what should happen instead:

```yaml
desired_state:
  description: "Team members go to simple web form, upload receipt image, system automatically extracts amount/category/date, accounting reviews extracted data and approves/rejects with one click."
  success_signals:
    - "No more expense emails to accounting@company.com"
    - "Accounting can see all pending receipts in one place"
    - "Receipt data auto-populated, not manually typed"
    - "Approved expenses automatically added to Google Sheets"
```

**Key principle:** Focus on *what exists when you're done*, not the activities to get there.

### Gap

What prevents the transition?

```yaml
gap:
  blockers:
    - "No web form exists for receipt upload"
    - "No OCR/extraction capability"
    - "No approval workflow"
  constraints:
    - "Must integrate with existing Google Sheets expense tracker"
    - "Must work on mobile (team members submit from phones)"
    - "Must not require accounting team to learn new complex software"
  dependencies:
    - "Image upload capability"
    - "OCR API (like Google Cloud Vision or similar)"
    - "Google Sheets API access"
```

**Key principle:** Be explicit about what can't change (constraints) vs. what needs to be built (blockers).

### Context

Who's affected and what systems exist?

```yaml
context:
  systems:
    - "Google Sheets expense tracker (current system of record)"
    - "Dropbox (current receipt storage)"
    - "Email (current submission method)"
  stakeholders:
    - "Team members (want simple submission)"
    - "Accounting (want less manual work)"
    - "Finance director (needs audit trail)"
  timeline: "Would like operational within 4-6 weeks"
```

## Step 2: Answer Outcome

Outcome defines **what exists when you're done**. Each condition must be **binary** (yes/no).

### Common Mistake

Don't say: "System should work well and be user-friendly."

Why it fails: Not binary. "Work well" is subjective.

### Good Outcomes

```yaml
outcome:
  conditions:
    - id: "O1"
      condition: "Web form exists where team members can upload receipt images"
      binary_test: "Can a team member navigate to URL, select image file, click submit?"
      evidence: "Screenshot of form with file selected and submit button"

    - id: "O2"
      condition: "System extracts amount, category, and date from receipt"
      binary_test: "After upload, do extracted fields appear for review?"
      evidence: "Screenshot showing extracted data fields populated"

    - id: "O3"
      condition: "Accounting can review and approve/reject submissions"
      binary_test: "Can accounting see pending receipts and click approve or reject?"
      evidence: "Screenshot of review interface with approve/reject buttons"

    - id: "O4"
      condition: "Approved expenses appear in Google Sheets automatically"
      binary_test: "After approval, does new row appear in sheet within 1 minute?"
      evidence: "Before/after screenshots of Google Sheets showing new row"

  completion_rule: "ALL"
```

**Key principles:**
- Each condition is a yes/no question
- Evidence is tangible (screenshot, log entry, API response)
- Together, these conditions define "done"

## Step 3: Answer Verify

Verify specifies **how you prove it worked**. This is about evidence, not just criteria.

### Test Scenario

Define what situation triggers verification:

```yaml
verify:
  test_scenario:
    description: "Upload 10 different receipt images (varying quality, formats, amounts) over 1 hour"
    preconditions:
      - "System deployed and accessible"
      - "Test Google Sheets connected"
      - "10 diverse receipt images prepared (restaurants, office supplies, travel)"
    inputs:
      - "10 receipt images (JPEG and PDF)"
      - "Manual ground truth (actual amounts/categories/dates)"
    duration: "1 hour for upload + review + verification"
```

### Success Criteria

What specific evidence demonstrates success?

```yaml
  success_criteria:
    - criterion: "All 10 receipts successfully uploaded"
      evidence: "Upload confirmation messages for each receipt"
      threshold: "100% upload success rate"

    - criterion: "Extraction accuracy ≥90% on amount field"
      evidence: "Comparison table: extracted amount vs. ground truth"
      threshold: "9 out of 10 amounts correct within $0.50"

    - criterion: "All approved receipts appear in Google Sheets"
      evidence: "Sheet row count increases by number of approvals"
      threshold: "100% of approved receipts added"

    - criterion: "End-to-end time <2 minutes per receipt"
      evidence: "Timestamp log from upload to sheet entry"
      threshold: "Average <2 min, max <5 min"
```

### Failure Criteria

What triggers rejection?

```yaml
  failure_criteria:
    - criterion: "Any upload fails without error message"
      evidence: "Upload attempt with no confirmation or error"

    - criterion: "Extraction accuracy <80% on amount"
      evidence: "More than 2 out of 10 amounts incorrect"

    - criterion: "Any approved receipt missing from sheet after 5 minutes"
      evidence: "Approval confirmation but no corresponding row"
```

**Key principle:** Failure criteria are explicit, not just "didn't meet success criteria."

## Step 4: Answer Exchange

Exchange defines **what value moves between parties**. This is not logistics—it's real stakes.

### Common Mistake

Don't say: "Builder delivers by March 15."

Why it fails: That's logistics (when), not value (what/why).

### Good Exchange

```yaml
exchange:
  parties:
    - party: "Company (Operator)"
      gives:
        - item: "$1,200 build cost"
          type: "money"
        - item: "Time to test and provide feedback"
          type: "time"
        - item: "Access to Google Sheets and receipt samples"
          type: "asset"
      gets:
        - item: "2-3 hours/week saved in accounting time"
          type: "time"
        - item: "Reduced error rate in expense tracking"
          type: "outcome"
        - item: "Better audit trail for receipts"
          type: "capability"
      value: "~$3,000/year labor savings, payback in 4-5 months"

    - party: "Builder"
      gives:
        - item: "15-20 hours implementation time"
          type: "time"
        - item: "Technical expertise in OCR and Google Sheets API"
          type: "capability"
      gets:
        - item: "$1,200 payment"
          type: "money"
        - item: "Portfolio case study"
          type: "asset"
      value: "$60-80/hour effective rate + reusable OCR integration pattern"

  completion:
    definition: "All O1-O4 conditions pass verification AND company confirms time savings in first month"
    observable: "Verification report showing O1-O4 evidence + company sign-off on satisfaction"

  disputes:
    process: "If O1-O4 pass but company claims value not delivered, review time-tracking data. If outcomes met per evidence, builder has delivered per agreement."
    escalation: "MOVE package defines technical success; business value realization is operator's responsibility after technical delivery."
```

**Key principles:**
- Both parties have real stakes
- Value is specific and measurable
- Completion is tied to outcomes, not arbitrary approval

## What MOVE Generates

You've now answered the four primitives. Here's what MOVE generates from those ~150 lines:

### Part 1: Contract
Your primitives formatted for agreement, with dual sign-off checkboxes.

### Part 2: Specifications

MOVE generates component specifications like:

**S1: Receipt Upload Form**
- Purpose: Allow team members to upload receipt images
- Must-do: File selection, validation, upload progress indicator
- Inputs: Image file (JPEG/PNG/PDF), submitter name/email
- Outputs: Upload confirmation, receipt ID
- States: Idle → File Selected → Uploading → Uploaded/Error
- Edge cases: File too large, unsupported format, network failure

**S2: OCR Extraction Service**
- Purpose: Extract amount, category, date from receipt image
- Must-do: Call OCR API, parse results, map to standard categories
- Inputs: Receipt image, receipt ID
- Outputs: Extracted fields (amount, category, date), confidence scores
- Edge cases: Low quality image, handwritten receipts, non-English text

*(And so on for S3: Review Interface, S4: Google Sheets Integration...)*

### Part 3: Testing

MOVE generates test cases:

**Unit Tests:**
- T1: Upload form accepts valid image files
- T2: Upload form rejects files >10MB
- T3: OCR extraction returns valid JSON structure
- T4: Category mapping handles unknown categories

**Integration Tests:**
- T5: End-to-end flow from upload to sheet entry
- T6: Rejection flow (accounting rejects, no sheet entry)

**Performance Tests:**
- T7: Upload completes within 30 seconds for 5MB file
- T8: OCR extraction completes within 60 seconds

Plus **synthetic test data**: 10 sample receipts with ground truth values.

### Part 4: Configuration

```yaml
# Required at deployment
google:
  sheets_id: ""           # Google Sheets ID for expense tracker
  credentials_json: ""    # Service account credentials

ocr:
  provider: "google_vision"  # or "aws_textract"
  api_key: ""             # API key for OCR service

storage:
  type: "local"           # or "s3", "gcs"
  path: "/receipts"       # Where to store receipt images

# Optional
settings:
  max_file_size_mb: 10
  allowed_formats: ["jpg", "jpeg", "png", "pdf"]
  extraction_timeout_sec: 60
```

Plus a **deployment checklist**:
- [ ] Create Google Sheets
- [ ] Set up service account
- [ ] Enable Cloud Vision API
- [ ] Configure storage location
- [ ] Test with sample receipt
- [ ] Verify sheet integration

### Part 5: Execution

State tracking matrix and handoff requirements for each phase (Define → Generate → Work → Compare → Learn → Next).

### Part 6: Boundaries

**In Scope (Phase 1):**
- Receipt image upload via web form
- OCR extraction of amount, category, date
- Accounting review and approval interface
- Automatic Google Sheets integration

**Out of Scope:**
- Multi-currency support
- Receipt image editing/annotation
- Automatic categorization (accounting must verify)
- Mobile app (web form accessible from mobile browser is sufficient)
- Historical receipt bulk import

### Part 7: Next MOVE

**If Phase 1 Succeeds:**
- Option 1: Add automatic email notifications to team members
- Option 2: Add expense reporting by department/project
- Option 3: Add receipt image search capability

**If Phase 1 Fails:**
- O1 failed → Fix upload form
- O2 failed → Improve OCR accuracy or add manual entry fallback
- O3 failed → Simplify review interface
- O4 failed → Debug Google Sheets API integration

## Summary: What You've Learned

You started with a business problem and answered four questions:

1. **Map** - Current state, desired state, gap, context
2. **Outcome** - Four binary conditions (O1-O4)
3. **Verify** - Test scenario, success/failure criteria, evidence
4. **Exchange** - What each party gives/gets, completion definition

From ~150 lines of operator input, MOVE generated:
- 4-6 component specifications with edge cases
- 10-15 test cases
- Configuration schema
- Deployment checklist
- Boundaries and scope control
- Failure debugging tree

**Total:** ~800-1,000 lines of builder-ready documentation.

## Next Steps

1. **Review a complete example**: See [Don's intake tool package](../../packages/don-intake/move-package.md) for a full worked example (~1,100 lines)

2. **Understand each primitive deeply**: Read [Four Primitives Explained](../concepts/four-primitives.md)

3. **Learn validation**: Review [Validating Packages](../guides/validating-packages.md) to ensure quality

4. **Try it yourself**: Answer the four questions for a real project you have in mind

## Common Questions

**Q: Do I really need to be this detailed?**

A: Yes. Vague primitives produce vague documentation. The more specific you are in the four questions, the more precise the generated package.

**Q: What if I don't know the technical details (APIs, platforms)?**

A: That's fine! Describe what you want to happen. MOVE generates a package, then the builder validates feasibility. If something's infeasible, they provide feedback and you refine.

**Q: Can I skip Evidence in Verify?**

A: No. Evidence is what makes verification objective. "System should be fast" is subjective. "Response time <2 seconds per API log" is verifiable.

**Q: What if the builder says the package is incomplete?**

A: This is the Builder Validation step. They identify gaps, you refine primitives, regenerate package. Work doesn't begin until both parties sign off.

## Ready for More?

- [Completing Primitives Guide](../guides/completing-primitives.md) - Detailed tips for each primitive
- [Protocol Specification](../../spec/MOVE-PROTOCOL-v1.0.md) - Complete technical reference
- [Why MOVE Exists](../concepts/why-move-exists.md) - First principles and context
