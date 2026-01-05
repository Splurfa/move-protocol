# MOVE Protocol Research Synthesis
**Date:** 2026-01-04
**Purpose:** Synthesize findings from SMALL Protocol, API contract patterns, and requirements standards research to inform MOVE Protocol refinement

---

## Executive Summary

This synthesis analyzes three research streams to answer critical questions about MOVE Protocol's design:

1. **SMALL Protocol** - MOVE's philosophical ancestor, focusing on agent execution contracts
2. **API Contract Patterns** - Technical systems for machine-readable coordination and enforcement
3. **Requirements Standards** - Human coordination frameworks and the "semantic gap" problem

**Key Finding:** MOVE occupies a unique position as a **generative coordination layer** that inherits SMALL's primitive philosophy while solving a different problem—operator-to-builder translation rather than agent execution contracts. The research reveals patterns for multi-layer enforcement, consumer-driven validation, and explicit gap acknowledgment that can significantly strengthen MOVE's design.

---

## 1. What Does MOVE Get From SMALL?

### SMALL Protocol Overview

**SMALL's 5 Primitives:**
- **Schema**: What's allowed?
- **Manifest**: What's intended?
- **Artifact**: What exists?
- **Lineage**: Where did it come from?
- **Lifecycle**: What happened to it?

**SMALL's Philosophy:**
> "If a system cannot answer these questions explicitly, it is unsafe for agents"

**Core Principles:**
- Single-agent execution for determinism
- Immutable artifacts, append-only lineage
- Failure handling: "Assumes failure" - rollback as new artifacts
- File-based protocol (no servers needed)
- Explicit contracts make AI execution auditable and traceable

### Principles MOVE Should Adopt from SMALL

#### ✅ 1. Minimal Primitives Philosophy

**SMALL Principle:** Five questions are sufficient to make agent execution safe and auditable.

**MOVE Application:** Four primitives (Map, Outcome, Verify, Exchange) are sufficient to generate builder-ready documentation. Resist expanding the primitive set.

**Rationale:** The power is in the *generative function* that produces complete documentation from minimal input, not in adding more input fields.

#### ✅ 2. "If X Cannot Answer These Questions, It Is Unsafe"

**SMALL Principle:** Explicit answers to essential questions are non-negotiable for safety.

**MOVE Application:** **"If a project cannot answer the four MOVE questions explicitly, it is unsafe to build."**

- No Map = undefined territory, scope creep inevitable
- No Outcome = no shared definition of "done", endless iteration
- No Verify = no proof, trust-based acceptance
- No Exchange = misaligned incentives, value asymmetry

This becomes MOVE's philosophical anchor.

#### ✅ 3. Immutability and Append-Only Lineage

**SMALL Principle:** Artifacts are immutable; changes are new artifacts with lineage tracking.

**MOVE Application:** MOVE packages should be versioned and immutable:
- Version 1.0: Initial MOVE package
- Version 1.1: Amended package (new artifact, references v1.0)
- Lineage: "v1.1 created because [reason], supersedes v1.0"

**Implementation:**
```yaml
# In MOVE package metadata
version: "1.1"
supersedes: "1.0"
reason: "Scope expanded to include calendar integration"
created: "2026-01-04T15:30:00Z"
```

This prevents "silent edits" and creates audit trail.

#### ✅ 4. Failure-Aware Design

**SMALL Principle:** "Assumes failure" - systems designed for rollback and recovery.

**MOVE Application:** MOVE packages should include failure modes and rollback procedures:
- What if builder can't meet technical requirements?
- What if operator provides incomplete configuration?
- What if integration dependencies fail?

**Add to MOVE Output Structure:**
```markdown
## Part 7: Failure Modes and Recovery

### Technical Failures
- **API unavailable**: Fallback to manual processing
- **Rate limits exceeded**: Queue with exponential backoff
- **Authentication failure**: Alert operator, halt processing

### Rollback Procedures
- **Partial deployment**: Revert to previous version
- **Data corruption**: Restore from backup, replay events
- **Configuration error**: Validation checklist before deployment
```

#### ✅ 5. File-Based, No Servers Required

**SMALL Principle:** Protocol operates via files, not services.

**MOVE Application:** A MOVE package is a **complete, portable document**. No server required to use it. Builder receives a markdown file (or structured format) and has everything needed.

This enables:
- Email delivery
- Version control (git)
- Offline review
- No vendor lock-in

### Where MOVE Diverges from SMALL (And Why)

#### 🔀 1. Multi-Agent vs Single-Agent

**SMALL:** Single-agent execution for determinism.

**MOVE:** Multi-party coordination (operator + builder, potentially multiple builders).

**Why Diverge:** MOVE's problem is human coordination, not agent execution determinism. Multiple stakeholders with different expertise must align.

#### 🔀 2. Generative Layer vs Execution Layer

**SMALL:** Focuses on *what agents do* with artifacts.

**MOVE:** Focuses on *generating documentation* that enables coordination.

**Why Diverge:** MOVE sits one layer above execution. It produces the contracts that builders (or agents) execute against.

**Relationship:**
```
Operator → MOVE (generates) → Documentation Package → SMALL (governs agent execution)
```

MOVE could *output* SMALL-compliant artifacts. For example:
- **Schema**: Configuration schema the operator must provide
- **Manifest**: What the builder intends to deliver
- **Artifact**: The deployed system
- **Lineage**: Development provenance
- **Lifecycle**: Deployment and operational history

MOVE generates the inputs; SMALL governs the execution.

#### 🔀 3. Human-Readable vs Machine-Executable

**SMALL:** Machine-readable contracts for agent execution.

**MOVE:** Human-readable documentation that *can be* machine-processed but prioritizes human comprehension.

**Why Diverge:** Operators are humans without technical training. Builders are humans with technical skills. The interface must be readable by both.

**Hybrid Approach:** MOVE packages could have dual formats:
- **Human layer**: Markdown with clear prose
- **Machine layer**: YAML/JSON structured data for tooling

Example:
```yaml
# move-package.yaml (machine-readable)
version: "1.0"
map:
  current_state: "Secretary manually processes meeting notes"
  desired_state: "Automated extraction and dispatch"
outcome:
  - condition: "Email sent within 5 minutes of recording completion"
    binary: true
  - condition: "Calendar event created with correct date"
    binary: true
```

```markdown
# move-package.md (human-readable)
## Map: Where Are We? Where Are We Going?

**Current State:** Don's secretary attends intake meetings, manually takes notes, sends follow-up emails, and creates calendar events. This costs $30-50 per meeting in labor.

**Desired State:** Don records meetings himself. System automatically extracts summary, assignee, and check-in date, then sends emails and creates calendar events without human intervention.
```

Both represent the same contract; different audiences.

---

## 2. What Can MOVE Learn from API Contracts?

The API contract research identified **10 patterns for coordination enforcement**. Here's how each applies to human coordination in MOVE:

### Pattern 1: Explicit Over Implicit

**API Pattern:** Required fields explicitly declared (`required: [id, name]`), not assumed.

**MOVE Application:**

**Current MOVE:** Outputs list includes "Specifications, Test Data, Test Cases, Configuration Schema, Deployment Checklist, Cost Analysis, Boundaries."

**Improvement:** Make explicit which outputs are *required* vs *optional* based on project scale.

```markdown
## MOVE Output Requirements

### Required (All Projects)
- [ ] Component specifications
- [ ] Outcome validation criteria
- [ ] Configuration schema
- [ ] Boundaries (in/out scope)

### Conditional (Based on Scale)
- [ ] Synthetic test data (if >3 components)
- [ ] Performance tests (if >100 requests/minute expected)
- [ ] Cost analysis (if recurring costs >$50/month)
- [ ] Deployment checklist (if >5 configuration parameters)
```

**Principle:** No "implied" deliverables. State them explicitly or they don't exist.

### Pattern 2: Consumer-Driven Contract Testing (Pact)

**API Pattern:** Consumers declare expectations; providers verify they satisfy ALL consumer needs before deploying.

**MOVE Application:** **Operator-driven specification testing.**

**Process:**
1. **Operator** answers four primitives
2. MOVE generates documentation package
3. **Operator reviews package:** "If I give this to a builder, do they have everything needed?"
4. **Builder reviews package:** "Can I build this from what's provided?"
5. Package isn't "complete" until BOTH parties validate

**Implementation:** Add validation checklist to MOVE package:

```markdown
## Part 8: Package Validation

### Operator Validation Checklist
- [ ] I can explain the Map to a non-technical person
- [ ] The Outcome conditions are binary (yes/no, no "mostly works")
- [ ] The Verify criteria produce evidence I can actually check
- [ ] The Exchange represents real value to me
- [ ] I can provide all items in the Configuration Schema

### Builder Validation Checklist
- [ ] I understand what system state changes (Map)
- [ ] I can implement all Outcome conditions
- [ ] I can produce the evidence specified in Verify
- [ ] The Exchange value is worth the effort
- [ ] All component specifications are technically feasible
- [ ] All dependencies are accessible to me
```

**Rationale:** Just like Pact prevents providers from breaking consumers, this prevents MOVE packages from being "theoretically complete" but practically unusable.

### Pattern 3: Single Source of Truth

**API Pattern:** One canonical OpenAPI document, referenced by all parties. No conflicting versions.

**MOVE Application:** **One canonical MOVE package per project.**

**Anti-pattern to avoid:**
- Operator has one version of requirements
- Builder has a different version
- Stakeholder has a third version from email thread

**Solution:** MOVE package gets a unique identifier and version:

```yaml
move_package_id: "don-intake-tool"
version: "1.0"
canonical_url: "https://example.com/packages/don-intake-tool-v1.0.md"
checksum: "sha256:a3b2c1..."
```

All parties reference the same document. Amendments create new versions with lineage.

### Pattern 4: Multi-Layer Enforcement

**API Pattern:** Validation at design-time (linting), build-time (contract tests), runtime (API gateway validation).

**MOVE Application:** Validation at three stages:

**Design-Time (Primitive Input):**
- Are all four primitives answered?
- Are Outcomes binary (yes/no)?
- Is Verify evidence-based (not just criteria)?
- Is Exchange value, not logistics?

**Build-Time (Package Generation):**
- Do specifications match primitives?
- Are test cases derived from Verify criteria?
- Does configuration schema align with components?
- Are boundaries consistent with Map?

**Execution-Time (Builder Delivery):**
- Does delivered system match specifications?
- Do test results satisfy Verify criteria?
- Were Outcome conditions met?
- Did Exchange occur as specified?

**Tool Concept:** MOVE Linter

```bash
# Command-line tool
move-lint package.yaml

# Checks:
# ✓ All four primitives present
# ✓ Outcomes are binary
# ✗ Verify contains criteria language ("should be fast") instead of evidence
#
# 1 error, 0 warnings
```

### Pattern 5: Versioning with Migration Paths

**API Pattern:** Semantic versioning (MAJOR.MINOR.PATCH) with deprecation schedules.

**MOVE Application:** Version MOVE packages with clear amendment process.

**Semantic Versioning for MOVE:**
- **MAJOR (2.0):** Breaking changes to primitives (Outcome conditions fundamentally changed)
- **MINOR (1.1):** Additive changes (new component added, scope expanded)
- **PATCH (1.0.1):** Clarifications, typo fixes, no functional change

**Deprecation Process:**
```markdown
## Version History

### v1.1 (2026-01-15)
**Type:** MINOR
**Changes:** Added S6 (Calendar Integration) component
**Supersedes:** v1.0
**Migration:** Builders on v1.0 can continue; v1.1 adds optional component
**Deprecation:** v1.0 remains valid until project completion

### v1.0 (2026-01-04)
**Type:** INITIAL
**Status:** Superseded by v1.1 but still valid for in-progress builds
```

### Pattern 6: Backward Compatibility by Default

**API Pattern:** Non-breaking changes (add optional field) don't require major version bump. Breaking changes (remove field, change type) do.

**MOVE Application:**

**Non-Breaking Changes (MINOR version):**
- Add new component
- Add optional configuration field
- Expand scope (but don't narrow)
- Add test cases
- Clarify ambiguous language

**Breaking Changes (MAJOR version):**
- Remove component
- Change Outcome condition from met to unmet (or vice versa)
- Narrow scope
- Remove configuration field
- Change Exchange terms

**Default Behavior:** Amendments should be additive unless operator explicitly chooses breaking change.

### Pattern 7: Contract-First vs Code-First

**API Pattern:** Contract-first = design API spec before coding. Prevents "build it then document it" failures.

**MOVE Application:** **Primitives-first is non-negotiable.**

**Process:**
1. Operator answers primitives
2. MOVE generates package
3. **Operator + Builder validate package**
4. Builder implements
5. Verification against original primitives

**Anti-pattern:** Builder starts coding, then tries to backfill MOVE package. This defeats the purpose.

**Principle:** MOVE package is the **contract agreed before work begins**, not documentation of work already done.

### Pattern 8: GraphQL-Style Introspection

**API Pattern:** Clients can query the schema itself to understand the contract.

**MOVE Application:** **Meta-documentation within MOVE packages.**

```markdown
## About This MOVE Package

**What is this document?**
This is a MOVE Protocol package—a complete specification generated from four operator questions (Map, Outcome, Verify, Exchange).

**How to use it:**
- **Operators:** Validate that this matches your intent (see Validation Checklist)
- **Builders:** Implement components S1-S6 per specifications
- **Verifiers:** Check delivered system against Outcome conditions using Verify evidence

**What if something is unclear?**
Ambiguity means the package is incomplete. Request clarification via the primitives:
- Unclear scope → Refine Map
- Unclear success → Refine Outcome
- Unclear proof → Refine Verify
- Unclear value → Refine Exchange
```

This "introspection" helps newcomers understand what they're reading and how to use it.

### Pattern 9: Centralized Contract Registry (Pact Broker)

**API Pattern:** Central registry stores all contracts, tracks dependencies, prevents incompatible deployments.

**MOVE Application:** **MOVE Package Repository** (future state).

**Concept:**
- Public registry of MOVE packages (anonymized/sanitized)
- Searchable by domain (CPA intake, medical scheduling, etc.)
- Reusable primitives and patterns
- Community validation ("This package worked for us")

**Benefits:**
- Operators see examples before creating their own
- Builders can reference similar projects
- Patterns emerge (e.g., "meeting recording + extraction" is common)
- Quality improves through community feedback

**MVP:** Even without a platform, MOVE packages could be shared via GitHub with metadata:

```yaml
# .move-metadata.yaml
domain: "professional_services"
subdomain: "CPA_intake"
tags: ["meeting_recording", "email_automation", "calendar_integration"]
status: "validated" # deployed and working
cost_per_use: "$0.20"
```

### Pattern 10: Automated Compliance Checking

**API Pattern:** CI/CD pipeline runs linters, breaking change detectors, security audits automatically.

**MOVE Application:** **move-lint** tool validates packages before builder handoff.

**Validation Rules:**
1. **Primitive Completeness:** All four primitives answered
2. **Binary Outcomes:** No "should be fast" or "mostly working"
3. **Evidence-Based Verify:** No criteria without measurement method
4. **Value-Based Exchange:** Not logistics ("deliver by Friday") but value ("$200/month saved")
5. **Specification Completeness:** Each component has inputs, outputs, states, edge cases
6. **Test Case Coverage:** Every Outcome has at least one test case
7. **Boundary Clarity:** In-scope items don't contradict out-of-scope

**Output:**
```
move-lint don-intake-package.yaml

✓ Primitives complete
✓ Outcomes are binary
✗ Verify criterion "emails should be sent quickly" is not evidence-based
  Suggestion: "Email delivery confirmed by SendGrid webhook within 5 minutes"
✓ Exchange is value-based
✓ Specifications complete
✗ Missing test case for Outcome condition "Calendar event created"

2 errors, 0 warnings
Package validation: FAILED
```

---

## 3. What Can MOVE Learn from Requirements Standards?

### The Standards Landscape

Based on user-provided research:

**IEEE 830:** Formal SRS (Software Requirements Specification)
- Principles: Correctness, unambiguity, completeness, consistency, verifiability

**User Stories + INVEST:** Informal but actionable
- Independent, Negotiable, Valuable, Estimable, Small, Testable

**JTBD (Jobs-To-Be-Done):** Outcome-focused
- "When [situation], I want to [motivation], so I can [expected outcome]"
- "Hire" metaphor: customers "hire" products to do a job

**Given-When-Then (Gherkin):** Behavioral specifications
- Living documentation, executable specs

**MoSCoW Prioritization:** Must/Should/Could/Won't have

**RTM (Requirements Traceability Matrix):** Maps requirements to design, code, tests

**The Semantic Gap:** 67% of initiatives fail due to translation loss between intent and implementation.

**Gödel's Theorem Insight:** The gap can never be fully closed; best practice is multiple frameworks + continuous dialogue.

### How MOVE Handles the Semantic Gap

**Key Insight:** MOVE doesn't *eliminate* the gap—it makes it **explicit and manageable**.

#### Strategy 1: Multiple Representations of the Same Truth

**Instead of:** One requirements document that tries to be everything.

**MOVE Approach:** Four primitives generate multiple *views* of the same project:

- **Map** → System architecture view
- **Outcome** → Acceptance test view
- **Verify** → Evidence collection view
- **Exchange** → Value exchange view
- **Specifications** → Component implementation view

Each view represents the *same project* from a different angle. Inconsistencies reveal gaps.

**Example:**
- **Map says:** "Automate email sending"
- **Outcome says:** "Email delivered within 5 minutes"
- **Verify says:** "SendGrid delivery webhook received"
- **Specification says:** "Component S5 integrates SendGrid API"

If any of these conflict, the gap is visible.

#### Strategy 2: Binary Outcomes (IEEE 830's "Verifiable")

**IEEE 830 Principle:** Requirements must be verifiable (testable).

**MOVE Application:** Outcome conditions are **binary**—no "mostly working" or "should be fast."

**Anti-pattern:**
```markdown
## Outcome
- System should be easy to use
- Emails should be sent quickly
- Calendar integration should be reliable
```

**MOVE Pattern:**
```markdown
## Outcome
- [ ] User completes recording upload in ≤3 clicks (binary: click count)
- [ ] Email delivered within 5 minutes of recording completion (binary: timestamp comparison)
- [ ] Calendar event created with <1% error rate over 100 events (binary: error rate threshold)
```

This eliminates semantic ambiguity at acceptance time.

#### Strategy 3: Evidence-Based Verify (Not Just Criteria)

**The Problem:** Requirements often specify *criteria* without specifying *how to measure*.

**Example:**
- Criterion: "System must be performant"
- Question: What's the measurement method?

**MOVE Approach:** Verify specifies the **evidence**, not just the goal.

```markdown
## Verify: How Do We Prove It Worked?

**Test Scenario:**
Upload 10 meeting recordings (5-15 minutes each) over 2 hours.

**Pass Criteria:**
1. All 10 transcriptions complete within 2 minutes of upload
   - Evidence: n8n execution logs showing start/end timestamps
2. All 10 emails delivered within 5 minutes
   - Evidence: SendGrid delivery confirmations
3. All 10 calendar events created with correct date
   - Evidence: Google Calendar API responses + manual inspection

**Fail Criteria:**
- Any transcription takes >2 minutes → FAIL
- Any email not delivered within 5 minutes → FAIL
- Any calendar event missing or wrong date → FAIL
```

This is **executable specification** (Given-When-Then), not vague criteria.

#### Strategy 4: Acknowledging the Gap (Gödel's Insight)

**Gödel's Theorem Applied:** No formal system can be both complete and consistent. There will always be edge cases and ambiguities.

**MOVE Response:** Build gap acknowledgment into the protocol.

**Add to MOVE Package Structure:**

```markdown
## Part 9: Known Ambiguities and Assumptions

### Assumptions Made
1. **Recording quality:** Assumes audio is clear enough for Whisper transcription (>60% accuracy)
2. **Email deliverability:** Assumes SendGrid API is available (99.9% uptime SLA)
3. **Calendar permissions:** Assumes operator has granted Google Calendar API access

### Unresolved Questions
1. **What if assignee email address is not in recording?**
   - Current: Operator manually enters during confirmation (S4)
   - Future: Extract from CRM integration
2. **What if check-in date is ambiguous ("next week")?**
   - Current: GPT-4 interprets relative to recording date
   - Fallback: Operator corrects during confirmation

### Out of Scope (Will Cause Failures)
- Multiple assignees per task (system assumes one)
- Recordings longer than 60 minutes (API timeout)
- Non-English languages (Whisper trained on English)
```

**Principle:** Make assumptions explicit. Don't pretend the spec is complete.

### Framework Mapping: Where MOVE Fits

| Framework | What It Provides | How MOVE Uses It |
|-----------|------------------|------------------|
| **IEEE 830** | Formal structure, verifiability | Binary Outcomes, specification completeness |
| **User Stories (INVEST)** | Human-readable, negotiable | Map primitive (operator language) |
| **JTBD** | Outcome focus, "hire" metaphor | Exchange primitive (why operator wants this) |
| **Given-When-Then** | Executable specs | Verify primitive structure |
| **MoSCoW** | Prioritization | Boundaries (in-scope = Must/Should, out-of-scope = Won't) |
| **RTM** | Traceability | Lineage (trace Outcome → Specification → Test Case) |

**MOVE's Unique Contribution:** It's not *another* framework competing with these. It's a **meta-framework** that generates output compatible with multiple standards.

**Example:** From MOVE primitives, you can generate:
- IEEE 830 SRS document
- User story backlog (INVEST format)
- Gherkin test scenarios (Given-When-Then)
- Requirements traceability matrix

The primitives are framework-agnostic; the outputs are framework-specific.

---

## 4. Where Does MOVE Fit in the Landscape?

### The Operator ↔ Builder Coordination Problem

**The Problem Space:**

Operators (people with business problems) need to coordinate with Builders (people with technical skills) to create custom software.

**Existing Solutions:**

| Solution | What It Solves | What It Misses |
|----------|----------------|----------------|
| **Traditional PRD Templates** | Structured requirements | Assumes operator can write technical specs |
| **No-Code Platforms (Zapier, n8n)** | Removes need for builder | Limited to pre-built components, no custom logic |
| **Consulting Firms** | Expert translation | Expensive ($50K+), relationship-dependent |
| **Upwork/Fiverr** | Access to builders | No coordination standard, trust-based |
| **AI Code Generators (GitHub Copilot, Cursor)** | Faster building | Still requires technical specs as input |
| **Product Management Tools (Jira, Asana)** | Task tracking | Assumes requirements already defined |

**None of these solve the interface problem:** Translating operator intent into builder-ready documentation **at small scale** ($500-$5K projects).

### What Existing Systems Get Right

**No-Code Platforms (Zapier, n8n):**
- ✅ Operator-friendly interface (visual, no coding)
- ✅ Pre-built integrations reduce specification burden
- ✅ Instant execution (no builder needed)

**Consulting Firms:**
- ✅ Expert translation between operator and technical domains
- ✅ Comprehensive documentation
- ✅ Quality assurance

**AI Code Generators:**
- ✅ Dramatically reduced build time/cost
- ✅ Handle implementation details

### What Existing Systems Miss

**No-Code Platforms:**
- ❌ Locked into platform capabilities (if it's not a pre-built node, you can't do it)
- ❌ No custom logic beyond conditionals

**Consulting Firms:**
- ❌ Too expensive for small operators ($50K minimum projects)
- ❌ Relationship-dependent (can't easily switch consultants mid-project)

**AI Code Generators:**
- ❌ Still require technical specs (garbage in, garbage out)
- ❌ Don't solve the coordination problem (operator can't write prompts for Cursor)

**Product Management Tools:**
- ❌ Assume PMs exist (small operators ARE the PM, but lack skills)
- ❌ No translation layer (just tracking what's already defined)

### MOVE's Unique Position

**MOVE fills the gap at the intersection of:**

1. **Small-scale projects** ($500-$5K) where consulting firms are too expensive
2. **Custom requirements** beyond no-code platform capabilities
3. **Non-technical operators** who can't write PRDs or technical specs
4. **Builder marketplace** where operators need portable specs to engage any qualified builder

**MOVE's Unique Value:**

| Dimension | MOVE's Approach | Unique Benefit |
|-----------|-----------------|----------------|
| **Input** | Four primitives (operator language) | No technical knowledge required |
| **Output** | Complete builder-ready documentation | Any qualified builder can execute |
| **Portability** | File-based, no platform lock-in | Switch builders without rework |
| **Scale** | Proportional overhead (4 questions → full docs) | Efficient for small projects |
| **Verification** | Evidence-based, binary outcomes | No ambiguity at acceptance |
| **Transparency** | Explicit costs, boundaries, assumptions | Prevents exploitation |

**Mental Model:**

```
Without MOVE:
Operator (business language) ----[GAP]---- Builder (technical language)
                ↑
         Communication failures, rework, disputes

With MOVE:
Operator → Four Primitives → MOVE (generates) → Complete Docs → Builder
                      ↑
              Standardized interface, portable, verifiable
```

### Competitive Landscape (Who Else Could Solve This?)

**1. OpenAI/Anthropic Could Build This:**
- Advantage: Best LLMs for generation
- Disadvantage: Not their business model (they sell API access, not coordination protocols)
- **MOVE's Position:** Protocol built *on top of* LLMs (platform-agnostic)

**2. No-Code Platforms Could Expand:**
- Advantage: Existing user base, operator-friendly UX
- Disadvantage: Platform lock-in conflicts with MOVE's portability
- **MOVE's Position:** Works *with* platforms (n8n can be the builder tool) but doesn't require them

**3. Upwork/Fiverr Could Standardize:**
- Advantage: Marketplace with operators and builders
- Disadvantage: No incentive to commoditize coordination (they profit from inefficiency)
- **MOVE's Position:** Marketplace-agnostic (use Upwork if you want, but MOVE makes switching easy)

**4. AI Agents (AutoGPT, etc.) Could Replace Builders:**
- Advantage: Even cheaper than human builders
- Disadvantage: Still need specifications (MOVE provides them)
- **MOVE's Position:** Works with AI builders (MOVE package → AI agent prompt)

**MOVE's Defensibility:** Not a platform or marketplace. It's a **protocol**—open, portable, improvable.

---

## 5. Key Assumptions and Risks

### Assumptions That Must Be True for MOVE to Work

#### Assumption 1: Operators Can Answer Four Questions

**Assumption:** Non-technical operators can accurately answer Map, Outcome, Verify, Exchange without assistance.

**Evidence For:**
- These are business questions, not technical questions
- User stories (INVEST) work with similar approach
- Don (CPA firm owner) successfully answered all four primitives

**Evidence Against:**
- Operators may struggle with binary Outcomes (tendency toward vague goals)
- Verify requires thinking about evidence, not just criteria (unfamiliar to many)
- Exchange might conflate value with logistics

**Risk Mitigation:**
- Provide examples and templates
- Build "MOVE Assistant" (guided interview tool)
- Offer primitive validation before generation

**Test:** Can 10 non-technical operators answer primitives without assistance? Success rate >80% = validated.

#### Assumption 2: Four Primitives Contain Sufficient Information

**Assumption:** MOVE can generate *complete* builder-ready documentation from just four primitives.

**Evidence For:**
- Don's intake tool package (1,200 lines) generated from four primitives
- API contracts work with minimal input (OpenAPI from endpoints + schemas)

**Evidence Against:**
- Edge cases may require more detail than primitives capture
- Technical constraints might not be knowable from primitives alone
- Integration dependencies require builder expertise to discover

**Risk Mitigation:**
- MOVE generation includes "Assumptions and Unknowns" section
- Builder review validates feasibility before work begins
- Iteration loop: if builder can't execute, refine primitives

**Test:** Do builders report primitives are sufficient? If >20% request clarifications, primitives may be insufficient.

#### Assumption 3: Builders Will Accept Generated Documentation

**Assumption:** Builders prefer MOVE-generated docs over custom PRDs or direct client communication.

**Evidence For:**
- Structured specs reduce ambiguity
- Binary outcomes reduce rework
- Evidence-based verification protects builders from "feels wrong" rejections

**Evidence Against:**
- Builders may prefer direct client relationships (recurring revenue)
- Generated docs might miss context that conversations provide
- "Not invented here" resistance

**Risk Mitigation:**
- MOVE packages can be amended by builders (they're not locked)
- Builder validation step ensures buy-in before work begins
- Emphasize time savings (no discovery phase needed)

**Test:** Survey builders: Would you accept MOVE packages as sufficient specs? Preference >50% = validated.

#### Assumption 4: The Generative Function Is Deterministic Enough

**Assumption:** Different runs of MOVE generation (e.g., via LLM) produce *functionally equivalent* outputs, even if wording varies.

**Evidence For:**
- Structured prompts with templates produce consistent outputs
- Validation rules enforce completeness

**Evidence Against:**
- LLMs are non-deterministic (temperature >0)
- Different models might interpret primitives differently
- "Functionally equivalent" is subjective

**Risk Mitigation:**
- Use structured output formats (YAML + Markdown)
- Version control tracks changes between generations
- Human review (operator + builder validation) is the final check

**Test:** Generate same package 10 times from identical primitives. Are outputs >90% similar in structure and requirements?

#### Assumption 5: Market Exists for Portable, Standardized Specs

**Assumption:** Operators value the ability to hand a MOVE package to *any* builder (portability).

**Evidence For:**
- Upwork/Fiverr prove builders are interchangeable commodities at some level
- Open-source thrives on shared standards
- API contracts work because of standardization

**Evidence Against:**
- Most operators have existing builder relationships
- Custom projects may require domain expertise (not just generic builders)
- Switching costs (trust, communication style) may outweigh portability benefits

**Risk Mitigation:**
- MOVE works for *new* projects (no switching cost)
- MOVE enables competitive bidding (multiple builders can quote from same spec)
- MOVE as insurance (if builder disappears, spec enables replacement)

**Test:** Survey operators: Would you pay for portable specs that enable builder switching? Willingness >40% = validated.

### Failure Modes

#### Failure Mode 1: Primitive Ambiguity

**Scenario:** Operator answers primitives, but answers are vague or contradictory.

**Example:**
- Map: "Make the system better"
- Outcome: "System should be more efficient"
- Verify: "Users should be happy"
- Exchange: "Save time"

**Impact:** MOVE generation produces vague documentation. Builder can't execute.

**Prevention:**
- Validation rules reject non-binary outcomes
- Evidence requirement forces specificity in Verify
- Examples guide operators toward precision

**Recovery:**
- move-lint catches ambiguity before generation
- Operator iterates on primitives until validation passes

#### Failure Mode 2: Generation Hallucination

**Scenario:** LLM-based MOVE generator invents requirements not present in primitives.

**Example:**
- Primitives mention "email automation"
- Generated docs include SMS notifications (not requested)

**Impact:** Scope creep, builder builds unrequested features, costs increase.

**Prevention:**
- Operator validation step: "Did I ask for this?"
- Traceability: Each specification references primitive it derives from
- Conservative generation (only explicit requirements)

**Recovery:**
- Operator reviews generated package, flags hallucinations
- Regenerate with constraints ("Do not add features beyond primitives")

#### Failure Mode 3: Builder Rejects Package as Infeasible

**Scenario:** MOVE package looks complete, but builder identifies technical impossibility.

**Example:**
- Outcome: "Real-time language translation with <100ms latency"
- Builder: "Impossible with current APIs"

**Impact:** Work can't begin, package must be revised.

**Prevention:**
- Builder validation step *before* work begins
- Technical feasibility checks in generation (if possible)

**Recovery:**
- Builder provides feedback: "X is infeasible because Y"
- Operator refines primitives (adjust Outcome to realistic latency)
- Regenerate package, re-validate

#### Failure Mode 4: Verification Criteria Are Gamed

**Scenario:** Builder satisfies Verify criteria technically but violates intent.

**Example:**
- Verify: "Calendar event created"
- Builder creates event with wrong date/time (but event exists)

**Impact:** Outcome not truly met, but evidence technically passes.

**Prevention:**
- Verify criteria must be **specific and complete**
- "Calendar event created with correct date extracted from recording"
- Multiple evidence points reduce gaming

**Recovery:**
- Operator reviews evidence, rejects if intent violated
- Refine Verify criteria for next version

#### Failure Mode 5: Exchange Misalignment

**Scenario:** Operator values outcome at $200/month, builder quotes $5K build cost. Economics don't work.

**Impact:** Project doesn't start (or operator overpays).

**Prevention:**
- Cost analysis in MOVE package (generated)
- Operator sees build cost estimate before engaging builder
- Market rates inform realistic expectations

**Recovery:**
- Operator adjusts scope (reduce features to lower cost)
- Or accepts economics don't work, doesn't proceed

---

## 6. Recommendations for MOVE Protocol

### Recommendation 1: Adopt SMALL's Philosophical Anchor

**Action:** Add to MOVE documentation:

> "If a project cannot answer the four MOVE questions explicitly, it is unsafe to build."

**Rationale:** This makes MOVE's value proposition clear. It's not "nice to have"—it's a safety requirement.

**Implementation:**
- Lead with this principle in why-move-exists.md
- Use it in marketing/positioning
- Build validation tools around it

### Recommendation 2: Implement Multi-Layer Validation (API Contract Pattern)

**Action:** Create validation at three stages:

1. **Primitive Validation (Design-Time):**
   - Tool: `move-lint primitives.yaml`
   - Checks: All four answered, outcomes are binary, verify has evidence, exchange is value

2. **Package Validation (Build-Time):**
   - Tool: `move-lint package.yaml`
   - Checks: Specifications match primitives, test coverage, boundary consistency

3. **Delivery Validation (Execution-Time):**
   - Tool: Evidence checklist from Verify section
   - Checks: Delivered system meets outcomes, evidence collected

**Rationale:** Prevents failures at each stage rather than discovering them at the end.

**Implementation:**
- Build move-lint CLI tool (MVP: rules-based validator)
- Integrate into MOVE package generation workflow
- Provide feedback loops (validation failures → primitive refinement)

### Recommendation 3: Add Consumer-Driven Validation (Pact Pattern)

**Action:** Require **dual validation** before package is "complete":

```markdown
## Package Status

- [ ] Operator Validation: I confirm this package matches my intent
- [ ] Builder Validation: I confirm I can build from this package

Package is NOT finalized until both checkboxes are marked.
```

**Rationale:** Prevents "looks good on paper" packages that builders can't execute.

**Implementation:**
- Add validation checklists to MOVE package template
- Track validation status in package metadata
- Work doesn't begin until both parties validate

### Recommendation 4: Adopt Immutability and Lineage (SMALL Pattern)

**Action:** Make MOVE packages versioned and immutable.

**Implementation:**

```yaml
# move-package-metadata.yaml
package_id: "don-intake-tool"
version: "1.1"
created: "2026-01-04T15:30:00Z"
author: "Don (operator)"
supersedes: "1.0"
reason: "Added calendar integration component"
lineage:
  - version: "1.0"
    created: "2026-01-01T10:00:00Z"
    reason: "Initial package"
```

**Rationale:**
- Prevents silent edits that cause confusion
- Creates audit trail for disputes
- Enables rollback if needed

### Recommendation 5: Build Hybrid Human/Machine Format (SMALL Divergence)

**Action:** Generate MOVE packages in **two formats**:

1. **Human-readable:** Markdown with prose explanations
2. **Machine-readable:** YAML/JSON with structured data

**Example:**

```bash
move generate primitives.yaml --output-format both

# Outputs:
# - package.md (for human reading)
# - package.yaml (for tooling/validation)
```

**Rationale:**
- Operators and builders need readable docs
- Tooling (linters, validators) needs structured data
- Best of both worlds

**Implementation:**
- YAML contains all primitives and structured requirements
- Markdown is generated from YAML (single source of truth)
- Both represent identical contract

### Recommendation 6: Make the Semantic Gap Explicit (Requirements Standards Insight)

**Action:** Add "Known Ambiguities and Assumptions" section to MOVE package template.

**Template:**

```markdown
## Part 9: Known Ambiguities and Assumptions

### Assumptions Made
1. [Assumption about environment, data, or behavior]
2. [Another assumption]

### Unresolved Questions
1. [Question that requires builder expertise to answer]
2. [Edge case that needs operator decision]

### Out of Scope (Will Cause Failures If Attempted)
1. [Explicit non-requirement]
2. [Technical limitation]
```

**Rationale:** Don't pretend specs are perfect. Make gaps visible so they can be managed.

**Implementation:**
- Generation includes this section automatically
- Prompts builder to identify assumptions during validation
- Operator confirms assumptions are acceptable

### Recommendation 7: Support Multiple Requirements Framework Outputs

**Action:** Allow MOVE to generate output in multiple standard formats.

**Capability:**

```bash
move generate primitives.yaml --format move       # Default MOVE package
move generate primitives.yaml --format ieee830    # IEEE 830 SRS document
move generate primitives.yaml --format userstory  # User story backlog (INVEST)
move generate primitives.yaml --format gherkin    # Gherkin test scenarios
```

**Rationale:**
- Different builders prefer different formats
- Enterprises may require IEEE 830 compliance
- Agile teams may want user stories
- MOVE primitives are framework-agnostic

**Implementation:**
- Build format-specific templates
- Map primitives to format requirements
- Maintain single source of truth (primitives) with multiple views

### Recommendation 8: Create Feedback Loop from Execution to Primitives

**Action:** After project completion, capture "what we learned" and feed it back to primitive refinement.

**Process:**

```markdown
## Part 10: Post-Execution Learning (Added After Delivery)

### What We Thought (Original Primitives)
- Map: [Original current → desired]
- Outcome: [Original conditions]
- Verify: [Original evidence]
- Exchange: [Original value]

### What We Learned
- **Map Refinement:** [Scope was actually X, not Y]
- **Outcome Refinement:** [Condition Z was too strict/loose]
- **Verify Refinement:** [Evidence A was insufficient, needed B]
- **Exchange Refinement:** [Actual value was higher/lower than expected]

### Recommended Primitives for Next Similar Project
[Updated primitives based on learning]
```

**Rationale:**
- Gödel's theorem: gap can't be closed, but can be narrowed through iteration
- Operator learns what good primitives look like
- Future projects benefit from past experience

**Implementation:**
- Optional section added post-delivery
- Feeds into package repository (if public sharing enabled)
- Informs primitive examples and templates

### Recommendation 9: Build Primitive Interview Tool (MOVE Assistant)

**Action:** Create guided interview tool to help operators answer primitives.

**Concept:**

```bash
move interview --project "CPA Intake Automation"

# Interactive prompts:
#
# MAP: Let's define your territory
# 1. What happens today? (current state)
#    > Secretary attends meetings, takes notes manually
# 2. What should happen instead? (desired state)
#    > I record meetings, system auto-extracts and sends emails
# 3. What changes in your world? (outcome for you)
#    > Save $30-50 per meeting in labor costs
#
# [Continues for Outcome, Verify, Exchange...]
#
# Generated: primitives.yaml
```

**Rationale:**
- Lowers barrier for operators unfamiliar with protocol
- Guides toward precise, complete answers
- Validates as it goes (prevents vague primitives)

**Implementation:**
- CLI tool with interactive prompts
- Examples and anti-examples for each primitive
- Validation before proceeding to next primitive
- Outputs primitives.yaml ready for generation

### Recommendation 10: Add Cost/Benefit Analysis to Generated Packages

**Action:** Automatically generate cost analysis from primitives.

**Generated Section:**

```markdown
## Appendix B: Economic Analysis

### Build Cost Estimate
- **Components:** 6 (S1-S6)
- **Complexity:** Medium (API integrations, no custom ML)
- **Estimated Build Time:** 20-30 hours
- **Market Rate:** $50-100/hour
- **Total Build Cost:** $1,000-$3,000

### Operating Cost Estimate
- **Transcription (GPT-4o):** $0.003/minute × 10 meetings/month × 10 min avg = $0.30/month
- **Extraction (GPT-4o-mini):** $0.004/meeting × 10 meetings/month = $0.04/month
- **SendGrid:** Free tier (up to 100 emails/day)
- **n8n Cloud:** $20/month
- **Google Calendar API:** Free
- **Total Operating Cost:** ~$20.34/month

### Value Delivered (From Exchange)
- **Labor Savings:** $30-50/meeting × 10 meetings/month = $300-500/month
- **Net Monthly Value:** $279.66-$479.66/month
- **Payback Period:** 2-6 months

### ROI Analysis
- **Year 1:** -$1,000 build cost + $3,596 savings = +$2,596
- **Year 2+:** $5,996/year savings
- **3-Year ROI:** 798% (assuming $1,500 build cost)
```

**Rationale:**
- Helps operators decide if project is worth it
- Transparent economics prevent builder exploitation
- Informs realistic Exchange primitive

**Implementation:**
- Generate from component count + Exchange primitive
- Use market rate databases for build cost estimates
- Calculate operating costs from API pricing (when available)

---

## Synthesis Conclusion: MOVE's Unique Positioning

### What MOVE Is (Clarified by Research)

MOVE is a **generative coordination protocol** that:

1. **Inherits SMALL's primitive philosophy** (minimal questions, maximum coordination)
2. **Applies API contract enforcement patterns** (multi-layer validation, consumer-driven testing)
3. **Acknowledges requirements standards' semantic gap** (explicit ambiguity, multiple frameworks)
4. **Solves a unique problem** (operator-to-builder translation at small scale)

### What Makes MOVE Different

**Not another requirements framework** competing with IEEE 830, INVEST, JTBD.

**Not an execution protocol** like SMALL (MOVE generates inputs for execution protocols).

**Not a platform** like no-code tools (MOVE is portable, platform-agnostic).

**Not a marketplace** like Upwork (MOVE enables marketplaces by standardizing coordination).

**MOVE is the missing interface layer** that emerged when AI collapsed build costs but coordination interfaces didn't keep up.

### Critical Success Factors

For MOVE to succeed, it must:

1. ✅ **Stay minimal** (four primitives, no creep)
2. ✅ **Generate complete docs** (builders can execute without clarifications >80% of the time)
3. ✅ **Enable validation** (operators and builders can verify packages before work)
4. ✅ **Be portable** (not locked to specific tools, platforms, or builders)
5. ✅ **Make gaps explicit** (acknowledge ambiguity, don't hide it)
6. ✅ **Prove operational** (Don's tool validates the protocol works in production)

### Next Steps for Protocol Development

**Priority 1 (Validation):**
- Complete Don's intake tool implementation
- Document gaps discovered during build
- Refine primitives based on learnings

**Priority 2 (Tooling):**
- Build move-lint validator
- Create MOVE Assistant (primitive interview tool)
- Generate dual format outputs (YAML + Markdown)

**Priority 3 (Documentation):**
- Adopt SMALL's safety principle ("If you can't answer four questions, unsafe to build")
- Add multi-layer validation checkpoints
- Include "Known Ambiguities" section in template

**Priority 4 (Ecosystem):**
- Create package repository (examples, patterns)
- Support multiple output formats (IEEE 830, user stories, Gherkin)
- Build feedback loop (post-execution learning)

---

## Research Citations

### SMALL Protocol
- Source: User-provided research findings
- Key insight: "If a system cannot answer these questions explicitly, it is unsafe for agents"
- Primitives: Schema, Manifest, Artifact, Lineage, Lifecycle
- Philosophy: Minimal primitives, maximum coordination, file-based execution

### API Contract Patterns
- Source: `/Users/splurfa/.claude/History/Research/2026-01/2026-01-04_api-contract-patterns-research.md`
- Key insights: Multi-layer enforcement, consumer-driven contracts, explicit over implicit
- Patterns: OpenAPI, AsyncAPI, GraphQL, gRPC, Pact, contract-first development
- Application: 10 patterns mapped to human coordination

### Requirements Standards
- Source: User-provided research findings
- Key insights: Semantic gap (67% failure rate), Gödel's theorem (gap never fully closed)
- Standards: IEEE 830, INVEST, JTBD, Given-When-Then, MoSCoW, RTM
- Application: Multiple frameworks + continuous dialogue as best practice

---

**Document Status:** Research synthesis complete
**Next Action:** Review with stakeholders, apply recommendations to MOVE Protocol v2 refinement
**Confidence:** High (research-backed, operationally grounded)
