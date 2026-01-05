# MOVE Package: [Project Name] (Phase [N])

**Version:** [X.X]
**Status:** [Draft | Ready for Builder | In Progress | Complete]

---

## What This Document Is

This is a **MOVE-generated package**.

The operator answered four questions (Map, Outcome, Verify, Exchange). MOVE generated everything else:

- [N] component specifications with edge case tables
- Synthetic test data for builder-side testing
- [N]+ test cases (unit, integration, performance)
- Configuration schema
- Deployment checklist
- Platform architecture
- Operating cost analysis

**Total: ~[N] lines of builder-ready documentation from four primitive inputs.**

This package demonstrates what MOVE produces. If the tool works, the protocol works.

---

# PART 1: CONTRACT

## Map

### Current State
- [What the operator does now]
- [Current constraints and dependencies]
- [Manual processes]
- [Existing limitations]

### Desired State
- [What the system will do]
- [Automated processes]
- [Expected outputs]
- [Operator independence]

### Gap
[What needs to change. What gets eliminated. What gets automated.]

---

## Outcome

Phase [N] is complete when all [N] conditions are true:

| # | Condition | Binary Test |
|---|-----------|-------------|
| O1 | [First outcome] | [Yes/no test: can user do X?] |
| O2 | [Second outcome] | [Yes/no test: does system produce Y?] |
| O3 | [Third outcome] | [Yes/no test: do Z exist?] |
| O4 | [Fourth outcome] | [Yes/no test: is state W true?] |

---

## Verify

### Success Criteria
All of the following must be true:
- [Criterion 1]
- [Criterion 2]
- [Criterion 3]
- [Performance metric: under X minutes/seconds]

### Failure Criteria
Any of the following:
- [Failure condition 1]
- [Failure condition 2]
- [Failure condition 3]

---

## Exchange

### Value Delivered

**To Buyer ([Operator Name]):**
- [Time saved per operation]
- [Operational improvement]
- [Consistency/reliability benefit]

**To Builder's Advocate ([Advocate Name]):**
- [Proof of capability delivered]
- [Real-world validation benefit]
- [Foundation for future work]

### Completion

Phase [N] is complete when:
- System works as specified
- [Operator] confirms it saves [resource/time]
- Value has transferred

---

# PART 2: SPECIFICATIONS

## Component Specifications

### S1: [Component Name]

**Purpose:** [What this component does]

**Must do:**
- [Action 1]
- [Action 2]
- [Action 3]

**Inputs:**
- [Input 1: source, format]
- [Input 2: source, format]

**Outputs:**
- [Output 1: format, destination]
- [Output 2: format, destination]

**States:**
1. [State 1 description]
2. [State 2 description]
3. [State 3 description]

**Edge cases:**

| Condition | Behavior |
|-----------|----------|
| [Edge case 1] | [Expected behavior] |
| [Edge case 2] | [Expected behavior] |
| [Edge case 3] | [Expected behavior] |

---

### S2: [Component Name]

**Purpose:** [What this component does]

**Must do:**
- [Action 1]
- [Action 2]

**Inputs:**
- [Input from previous component]

**Outputs:**
```
{
  field1: type,
  field2: type,
  field3: type
}
```

**Service options (builder chooses):**
- [Option 1]
- [Option 2 (recommended — reason)]
- [Option 3]

**Edge cases:**

| Condition | Behavior |
|-----------|----------|
| [Edge case 1] | [Expected behavior] |
| [Edge case 2] | [Expected behavior] |

---

## Integration Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│                           USER FLOW                                 │
└─────────────────────────────────────────────────────────────────────┘

[User action]
      │
      ▼
┌─────────────┐
│  S1: [Name] │ ──── [Action] ────▶ [State]
│             │ ◀─── [Action] ────▶ [State]
└─────────────┘
      │ [data type]
      ▼
┌─────────────┐
│ S2: [Name]  │ ──── [Process] ────▶ [Wait/Output]
│             │ ◀─── [Result] ──────┘
└─────────────┘
      │
      ▼
[Final state]
```

---

# PART 3: TESTING

## Test Philosophy

**Builder tests everything before delivery.**
**Buyer provides nothing until deployment.**
**All tests use synthetic data.**

---

## Synthetic Test Data

### Test [Data Type]

Builder creates these [items]:

| ID | [Data Description] | Expected [Output] |
|----|-------------------|-------------------|
| D1 | [Data 1] | [Expected result 1] |
| D2 | [Data 2] | [Expected result 2] |
| D3 | [Data 3] | [Expected result 3] |

### Test Configuration

```
{
  [service1]: {
    [key1]: "value1",
    [key2]: "value2"
  },
  [service2]: {
    [key1]: "value1"
  }
}
```

---

## Test Cases

### Unit Tests (per component)

**S1: [Component Name]**

| Test | Action | Expected |
|------|--------|----------|
| T1.1 | [Action] | [Expected behavior] |
| T1.2 | [Action] | [Expected behavior] |
| T1.3 | [Edge case action] | [Expected edge behavior] |

**S2: [Component Name]**

| Test | Input | Expected |
|------|-------|----------|
| T2.1 | [Input 1] | [Output 1] |
| T2.2 | [Input 2] | [Output 2] |

---

### Integration Tests (end-to-end)

| Test | Scenario | Expected |
|------|----------|----------|
| E2E-1 | Full flow with [scenario 1] | [All steps complete] |
| E2E-2 | Full flow with [scenario 2] | [Stops at component X, user action, completes] |
| E2E-3 | Full flow with [error scenario] | [Error handling, recovery] |

---

### Performance Tests

| Test | Criteria |
|------|----------|
| P1 | [Component] completes in < [X] seconds for [condition] |
| P2 | [Component] completes in < [X] seconds |
| P3 | Full flow (start → complete) < [X] minutes |

---

## Test Evidence

Builder documents results before delivery:

```
Test Run: [Date]
Environment: [Staging URL or local]

Unit Tests:
- T1.1: PASS
- T1.2: PASS
...

Integration Tests:
- E2E-1: PASS
- E2E-2: PASS
...

Performance Tests:
- P1: PASS ([X] seconds)
- P2: PASS ([X] seconds)
...

All tests passing: YES / NO
Notes: [any issues or observations]
```

---

# PART 4: CONFIGURATION

## Configuration Schema

Builder creates system. Configuration values are filled at deployment.

```yaml
# MOVE Package Configuration
# [Project Name] - Phase [N]

# === REQUIRED AT DEPLOYMENT ===

[service1]:
  # [Description]
  [key1]: ""  # e.g., "example@domain.com"

  # [Service credentials]
  provider: ""  # "option1" | "option2" | "option3"
  apiKey: ""   # API key for service
  [key2]: ""  # e.g., "value"

[service2]:
  # [Description]
  provider: ""  # "option1" | "option2"

  credentials: {}  # OAuth or other credentials
  [key]: ""   # Service-specific configuration

# === OPTIONAL ===

notifications:
  # [Additional notification configuration]
  recipients: []
    # - "email@domain.com"

defaults:
  # [Default settings]
  [setting1]: "value"  # Description
  [setting2]: 30  # Description (units)

features:
  # [Feature flags]
  [feature1]: true  # Enable/disable feature 1
  [feature2]: false  # Enable/disable feature 2
```

---

## Deployment Checklist

Builder completes this with buyer at deployment:

```
Deployment Date: ___________
Deploying to: ___________

[ ] 1. [Service 1] Configuration
    - [Key setting]: ___________
    - [Provider]: ___________
    - API key: configured
    - Test [action]: [ ] PASS / [ ] FAIL

[ ] 2. [Service 2] Configuration
    - Provider: ___________
    - Credentials: configured
    - Test [action]: [ ] PASS / [ ] FAIL

[ ] 3. [Configuration Item 3]
    - [Setting]: ___________
    - [Validation]: [ ] YES / [ ] NO

[ ] 4. End-to-End Verification
    - Full flow test in production: [ ] PASS / [ ] FAIL
    - [Operator] can access system: [ ] YES / [ ] NO
    - [Operator] completed test run: [ ] YES / [ ] SKIPPED

Deployment Status: [ ] COMPLETE / [ ] ISSUES
Notes: ___________
```

---

# PART 5: EXECUTION

## State Tracking

| Phase | Status | Date | Notes |
|-------|--------|------|-------|
| Contract | Complete | | |
| Specifications | Complete | | |
| Build | Not started | | |
| Testing | Not started | | |
| Test Evidence | Not started | | |
| Deployment | Not started | | |
| Live | Not started | | |

---

## Handoff Requirements

**For build to start, builder needs:**
- This document
- Nothing else

**For deployment to happen, builder delivers:**
- Working system (hosted or deployable)
- Test evidence (all tests passing)
- Configuration instructions

**For deployment to complete, buyer provides:**
- Configuration values (see schema)
- [X] minutes for deployment walkthrough

---

## Compare

After deployment, verify against Outcomes:

| Outcome | Met? | Evidence |
|---------|------|----------|
| O1: [Outcome 1] | | [Evidence type] |
| O2: [Outcome 2] | | [Evidence type] |
| O3: [Outcome 3] | | [Evidence type] |
| O4: [Outcome 4] | | [Evidence type] |

---

## Learn

*To be filled after deployment:*

**What worked:**
-

**What didn't:**
-

**What we'd change:**
-

**User feedback:**
-

**Phase [N+1] implications:**
-

---

# PART 6: BOUNDARIES

## In Scope (Phase [N])

- [Included feature 1]
- [Included feature 2]
- [Included capability 3]
- [Technical approach 1]
- [Testing approach]

## Out of Scope (Phase [N])

- [Excluded feature 1]
- [Excluded feature 2]
- [Excluded capability 3]
- [Future consideration 1]
- [Future consideration 2]

---

# PART 7: NEXT MOVE

## If Phase [N] Passes

Phase [N+1] scope:
- [Enhancement 1]
- [Enhancement 2]
- [New capability 1]
- Optional: [Nice-to-have feature]

## If Phase [N] Fails

Identify failure point:
- If Outcome O1 failed → [fix component X]
- If Outcome O2 failed → [fix component Y]
- If Outcome O3 failed → [fix component Z]
- If Outcome O4 failed → [fix component W]

Retest against same Verify criteria. Do not expand scope until Phase [N] passes.

---

# APPENDIX A: GLOSSARY

| Term | Definition |
|------|------------|
| [Term 1] | [Definition] |
| [Term 2] | [Definition] |
| [Term 3] | [Definition] |

---

# APPENDIX B: EXECUTION PLATFORM

## Platform: [Platform Name]

**Why [Platform Name]:**
- [Reason 1]
- [Reason 2]
- [Capability 1]
- [Future-proofing consideration]

**Architecture:**

```
┌─────────────────────────────────────────────────────────────────────┐
│                         SYSTEM ARCHITECTURE                         │
└─────────────────────────────────────────────────────────────────────┘

┌──────────────┐      ┌──────────────────────────────────────────────┐
│   Frontend   │      │              [Platform]                      │
│              │─────▶│                                              │
│  - [Feature] │      │  ┌─────────┐  ┌─────────┐  ┌─────────┐      │
│  - [Feature] │      │  │[Service]│─▶│[Service]│─▶│[Service]│      │
└──────────────┘      │  └─────────┘  └─────────┘  └─────────┘      │
                      └──────────────────────────────────────────────┘
```

**[Platform] Workflow Structure:**

1. [Step 1] — [description]
2. [Step 2] — [description]
3. [Step 3] — [description]

---

# APPENDIX C: OPERATING COSTS

## Pricing Basis ([Month Year])

All costs based on [service provider] pricing.

---

## [Service Category 1] Costs

| Service | Cost/[Unit] | Notes |
|---------|-------------|-------|
| [Option 1] | $X.XX | [Description] |
| [Option 2] | $X.XX | Recommended — [reason] |

---

## Total Cost Per [Operation]

| Config | [Service 1] | [Service 2] | Per [Operation] |
|--------|-------------|-------------|-----------------|
| **Budget** | [Option] | [Option] | **$X.XX** |
| **Balanced** | [Option] | [Option] | **$X.XX** |
| **Premium** | [Option] | [Option] | **$X.XX** |

**Recommendation:** [Config name]. [Reasoning].

---

## Monthly Operating Cost Estimates

| [Operations]/Month | Budget | Balanced | Premium |
|-------------------|--------|----------|---------|
| 10 | $X.XX | $X.XX | $X.XX |
| 25 | $X.XX | $X.XX | $X.XX |
| 50 | $X.XX | $X.XX | $X.XX |

---

## Cost Comparison: Current vs. New

### Current State ([Manual Process])

| Item | Estimated Cost |
|------|----------------|
| [Resource] time | $X-Y/[operation] |
| Opportunity cost | Variable |

### New State (Automated)

| Item | Cost |
|------|------|
| API + Platform | $X.XX/[operation] |
| [Operator] time | Negligible |

**Savings per [operation]:** ~$X-Y
**Savings per month ([N] [operations]):** ~$X-Y
**Payback period:** [Timeframe]

---

**End of MOVE Package**
