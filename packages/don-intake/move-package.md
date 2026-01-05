# MOVE Package: Don's Intake Tool (Phase 1)

**Version:** 2.0
**Status:** Ready for Builder

---

## What This Document Is

This is a **MOVE-generated package**.

The operator answered four questions (Map, Outcome, Verify, Exchange). MOVE generated everything else:

- 6 component specifications with edge case tables
- Synthetic test data for builder-side testing
- 30+ test cases (unit, integration, performance)
- Configuration schema
- Deployment checklist
- Platform architecture (n8n)
- Operating cost analysis (January 2026 pricing)

**Total: ~1,100 lines of builder-ready documentation from four primitive inputs.**

This package demonstrates what MOVE produces. If the tool works, the protocol works.

---

# PART 1: CONTRACT

## Map

### Current State
- Secretary attends intake meetings
- Secretary captures: meeting notes, assignee, Don's check-in date
- Secretary manually sends emails and creates calendar events
- Don is dependent on secretary availability

### Desired State
- Don records intake meetings himself
- System produces: summary, assignee, check-in date
- System executes: emails sent, calendar event created
- Secretary receives notification (no manual work required)

### Gap
Secretary's presence and manual work are eliminated. Don operates independently.

---

## Outcome

Phase 1 is complete when all four conditions are true:

| # | Condition | Binary Test |
|---|-----------|-------------|
| O1 | Recording interface exists | Don can open UI, start recording, stop recording |
| O2 | System produces summary, assignee, check-in date | Output contains all three fields, user can view and edit them |
| O3 | Relevant parties receive notifications | Emails arrive at configured addresses |
| O4 | Check-in appears on Don's calendar | Calendar event exists with correct date and title |

---

## Verify

### Success Criteria
All of the following must be true:
- Recording UI loads and functions
- Audio is captured and transcribed accurately
- Extraction produces summary, assignee, check-in date
- User can view, edit, and confirm all fields
- Emails send to all configured recipients
- Calendar event appears on configured calendar
- Total time from stop-recording to all outputs complete: under 5 minutes

### Failure Criteria
Any of the following:
- UI does not load
- Recording fails to capture audio
- Transcription returns empty or error
- Extraction returns no usable output
- User cannot edit fields
- Email fails to send after retry
- Calendar event fails to create after retry

---

## Exchange

### Value Delivered

**To Buyer (Don):**
- Time saved per intake (eliminates manual note-taking, email drafting, calendar creation)
- Operational independence (no longer needs secretary in the meeting)
- Consistency (every intake produces the same outputs)

**To Builder's Advocate (Nephew):**
- Proof of capability delivered
- Real-world validation of MOVE Protocol
- Foundation for future work

### Completion

Phase 1 is complete when:
- System works as specified
- Don confirms it saves him time
- Value has transferred

---

# PART 2: SPECIFICATIONS

## Component Specifications

### S1: Recording UI

**Purpose:** Capture audio from user's device

**Must do:**
- Display start button when idle
- On start: request microphone permission (if not granted), begin capturing audio, show recording indicator with elapsed time
- Display pause button while recording
- On pause: pause capturing, show paused state, keep timer visible (not running)
- Display resume button while paused
- On resume: continue capturing, resume timer
- Display stop button while recording or paused
- On stop: cease capturing, concatenate audio chunks (if paused/resumed), store audio file, display processing state, pass audio to S2

**Inputs:** 
- User action: tap start
- User action: tap pause
- User action: tap resume
- User action: tap stop

**Outputs:** 
- Audio file (format: webm, mp3, wav, or m4a)
- Minimum quality: 16kHz sample rate, sufficient for speech recognition

**States:**
1. Idle (start button visible)
2. Recording (pause + stop buttons visible, timer running)
3. Paused (resume + stop buttons visible, timer frozen, "Paused" indicator)
4. Processing (loading indicator)
5. Error (error message, retry option)

**Edge cases:**

| Condition | Behavior |
|-----------|----------|
| Microphone permission denied | Display: "Microphone access required. Please enable in browser settings." Remain in Idle. |
| User stops immediately (< 3 seconds) | Accept audio, proceed. Extraction may return empty fields — handled in S4. |
| User pauses and never resumes | Stop button still available. On stop: save captured audio, proceed. |
| User pauses/resumes multiple times | Concatenate all audio chunks into single file on stop. |
| User closes browser while recording | Best effort: save partial audio if possible. No guarantee. |
| User closes browser while paused | Same as above — no guarantee. |
| Recording exceeds 60 minutes | Auto-stop, proceed with captured audio, display: "Recording limit reached." |
| Device has no microphone | Display: "No microphone detected." Remain in Idle. |
| Browser not supported | Display: "Please use Chrome, Firefox, Safari, or Edge." |

---

### S2: Transcription

**Purpose:** Convert audio to text

**Must do:**
- Accept audio file from S1
- Send to transcription service
- Return text transcript
- Handle errors gracefully

**Inputs:** 
- Audio file from S1

**Outputs:** 
- Transcript object:
```
{
  text: string,
  confidence: number (0-1),
  duration: number (seconds)
}
```

**Service options (builder chooses):**
- OpenAI Whisper API
- GPT-4o Transcribe
- GPT-4o Mini Transcribe (recommended — half cost, sufficient accuracy)
- Deepgram
- AssemblyAI
- Local Whisper model
- Any service that accepts audio and returns text

**Recommended:** GPT-4o Mini Transcribe at $0.003/minute

**Edge cases:**

| Condition | Behavior |
|-----------|----------|
| Audio is silent | Return: { text: "", confidence: 1.0, duration: X }. Proceed to S3. |
| Audio is noise/unintelligible | Return whatever service returns. Extraction handles low-quality input. |
| Audio is corrupted/unreadable | Return error. UI displays: "Could not process audio. Please try again." Allow re-record. |
| Service unavailable | Retry 3 times with 2-second delay. If still failing: display error, allow retry. |
| Service timeout (> 120 seconds) | Treat as unavailable. |
| Audio too long for service limits | Split into chunks, transcribe sequentially, concatenate results. |

---

### S3: Extraction

**Purpose:** Extract structured data from transcript

**Must do:**
- Accept transcript from S2
- Extract three fields:
  - **Summary:** 2-5 sentence overview of meeting content
  - **Assignee:** Staff member name mentioned as taking responsibility for client
  - **Check-in date:** Date/time mentioned for Don's follow-up
- Return structured data with confidence indicators

**Inputs:** 
- Transcript object from S2

**Outputs:**
```
{
  summary: {
    value: string | null,
    confidence: "high" | "medium" | "low" | "none"
  },
  assignee: {
    value: string | null,
    confidence: "high" | "medium" | "low" | "none",
    alternatives: string[]  // other names mentioned
  },
  checkInDate: {
    value: ISO-8601 date string | null,
    confidence: "high" | "medium" | "low" | "none",
    rawText: string | null  // original text that was parsed, e.g., "next Tuesday"
  }
}
```

**Extraction logic:**

**Model:** GPT-5 Mini recommended ($0.25/$2.00 per 1M tokens). GPT-5 Nano acceptable for budget deployments.

*Summary:*
- Use LLM to generate 2-5 sentence summary of transcript
- If transcript is empty: value = null, confidence = "none"
- If transcript is very short (< 50 words): confidence = "low"

*Assignee:*
- Look for patterns: "[Name] will handle this", "assigned to [Name]", "this goes to [Name]", "[Name] is taking this client"
- Cross-reference against staff list if provided in configuration
- If no staff list: extract any name that appears in assignment context
- If multiple names: primary = most likely assignee, others in alternatives array
- If no assignment language found: value = null, confidence = "none"

*Check-in date:*
- Look for patterns: "check in on [date]", "follow up [date]", "let's revisit [date]", "I'll check back [date]"
- Parse relative dates ("next Tuesday", "in two weeks", "end of month") relative to current date
- If time mentioned: include time. If no time: leave time empty (default applied in S6)
- If no date language found: value = null, confidence = "none"
- Store rawText so user can see what was interpreted

**Edge cases:**

| Condition | Behavior |
|-----------|----------|
| Empty transcript | Return all nulls with confidence "none". User must fill manually in S4. |
| No assignee mentioned | assignee.value = null. User must fill in S4. |
| No date mentioned | checkInDate.value = null. User must fill in S4. |
| Multiple assignees mentioned | First/primary in value, others in alternatives. User can change in S4. |
| Ambiguous date ("soon", "later") | value = null, rawText = "soon". User must clarify in S4. |
| Date is in the past | Parse anyway, flag in S4 for user to confirm/fix. |
| Name matches multiple staff (e.g., "Sarah" when two Sarahs exist) | Return matched name, list alternatives. User clarifies in S4. |
| Transcript is not English | Best effort extraction. May have low confidence. |

---

### S4: Confirmation UI

**Purpose:** Display extracted data, allow editing, collect confirmation

**Must do:**
- Display all three fields with their extracted values
- Indicate confidence level visually (e.g., low confidence = highlighted, needs attention)
- Allow editing of all fields
- Validate all required fields are filled before allowing confirmation
- On confirm: pass data to S5 and S6

**Inputs:**
- Extraction output from S3
- Configuration (staff list for dropdown, if provided)

**Outputs:**
```
{
  summary: string,        // required, non-empty
  assignee: string,       // required, non-empty
  assigneeEmail: string,  // required, valid email (looked up from config or entered)
  checkInDate: ISO-8601,  // required, valid date
  checkInTime: string,    // optional, defaults to config default
  clientName: string      // optional, if configured
}
```

**UI Elements:**

| Field | Display | Edit Control | Validation |
|-------|---------|--------------|------------|
| Summary | Multi-line text | Textarea | Required, min 10 characters |
| Assignee | Name + confidence indicator | Dropdown (if staff list) or text input | Required |
| Assignee Email | Email address | Auto-filled from staff list or text input | Required, valid email format |
| Check-in Date | Parsed date + raw text shown | Date picker | Required, must be valid date |
| Check-in Time | Time or "default" | Time picker or checkbox for default | Optional |
| Client Name | Text (if enabled) | Text input | Optional unless configured as required |

**Visual states:**

| Confidence | Visual Treatment |
|------------|------------------|
| high | Normal display, green checkmark |
| medium | Yellow highlight, "please verify" |
| low | Orange highlight, "needs attention" |
| none | Red highlight, field empty, "required" |

**Buttons:**
- **Confirm:** Enabled only when all required fields valid. On tap: show loading, trigger S5 + S6.
- **Start Over:** Returns to S1. Clears all data.

**Edge cases:**

| Condition | Behavior |
|-----------|----------|
| User changes assignee | If staff list exists: update email from list. If not in list: prompt for email. |
| User enters date in past | Show warning: "This date is in the past. Continue anyway?" Allow confirmation. |
| User tries to confirm with empty required field | Disable confirm button. Highlight empty field. |
| User closes browser before confirming | No action taken. Data lost. (Acceptable for Phase 1.) |
| User clicks confirm multiple times | Disable button on first click. Prevent duplicate sends. |

---

### S5: Email Dispatch

**Purpose:** Send notification emails to configured recipients

**Must do:**
- Send email to assignee
- Send email to Don
- Send email to additional configured recipients (if any)
- Use confirmed data from S4
- Handle failures gracefully

**Inputs:**
- Confirmed data from S4
- Configuration (email addresses, sender settings)

**Outputs:**
- Success: list of sent emails
- Failure: list of failed emails with error details

**Email content:**

*To Assignee:*
```
To: [assignee email]
Subject: New Client Assigned - [Client Name or "Intake Meeting"]

You have been assigned a new client.

Summary:
[Summary text]

Don's check-in scheduled for: [Check-in Date] at [Check-in Time]

---
This email was automatically generated by Don's Intake Tool.
```

*To Don:*
```
To: [Don's email]
Subject: Intake Complete - [Client Name or "Intake Meeting"]

Intake meeting processed.

Summary:
[Summary text]

Assigned to: [Assignee Name]
Your check-in: [Check-in Date] at [Check-in Time] (calendar event created)

---
This email was automatically generated by Don's Intake Tool.
```

*To Additional Recipients (if configured):*
```
To: [recipient email]
Subject: Intake Notification - [Client Name or "Intake Meeting"]

An intake meeting has been processed.

Summary:
[Summary text]

Assigned to: [Assignee Name]
Don's check-in: [Check-in Date]

---
This email was automatically generated by Don's Intake Tool.
```

**Service options (builder chooses):**
- SendGrid
- Mailgun
- AWS SES
- SMTP (direct)
- Resend
- Any service that sends email

**Edge cases:**

| Condition | Behavior |
|-----------|----------|
| Invalid email address | Skip that recipient, log error, continue with others. Report in final status. |
| Email service unavailable | Retry 3 times with 2-second delay. If still failing: report failure, allow manual retry. |
| All emails fail | Display error: "Emails could not be sent. Please check configuration and retry." Show retry button. |
| Some emails succeed, some fail | Report partial success: "2 of 3 emails sent. Failed: [address]. Retry?" |
| Email marked as spam | Out of scope — sender reputation issue, not system issue. |

---

### S6: Calendar Creation

**Purpose:** Create check-in event on Don's calendar

**Must do:**
- Create single calendar event on configured calendar
- Set correct date and time
- Set meaningful title
- Handle failures gracefully

**Inputs:**
- Confirmed data from S4
- Configuration (calendar credentials, calendar ID)

**Outputs:**
- Success: event ID, event link (if available)
- Failure: error details

**Event details:**

| Field | Value |
|-------|-------|
| Title | "Check-in: [Client Name]" or "Check-in: Intake" if no client name |
| Date | Check-in date from confirmed data |
| Time | Check-in time from confirmed data, or config default (default: 9:00 AM) |
| Duration | 30 minutes (default) or configured duration |
| Description | "Client: [Client Name]\nAssigned to: [Assignee]\n\nSummary:\n[Summary]" |
| Calendar | Don's calendar (from config) |

**Service options (builder chooses):**
- Google Calendar API
- Microsoft Outlook/Graph API
- CalDAV (generic)
- Any calendar service with API access

**Edge cases:**

| Condition | Behavior |
|-----------|----------|
| Calendar service unavailable | Retry 3 times with 2-second delay. If still failing: report failure, allow retry. |
| Invalid credentials | Display: "Calendar access failed. Please check configuration." |
| Date/time conflict (existing event) | Create anyway. Don resolves conflicts manually. (Phase 1 scope.) |
| Calendar not found | Display: "Calendar not found. Please check configuration." |
| Time zone mismatch | Use calendar's time zone. Display time in that zone. |
| Event creation succeeds but link unavailable | Report success without link. Acceptable. |

---

## Integration Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│                           USER FLOW                                 │
└─────────────────────────────────────────────────────────────────────┘

[User opens app]
      │
      ▼
┌─────────────┐
│  S1: Record │ ──── User taps Start ────▶ Recording...
│     UI      │ ◀─── User taps Pause ────▶ Paused...
│             │ ◀─── User taps Resume ───▶ Recording...
│             │ ◀─── User taps Stop ─────┘
└─────────────┘
      │ audio file
      ▼
┌─────────────┐
│ S2: Transcribe │ ──── Send to service ────▶ Wait...
│              │ ◀─── Receive transcript ───┘
└─────────────┘
      │ transcript
      ▼
┌─────────────┐
│ S3: Extract │ ──── Process with LLM ────▶ Parse...
│             │ ◀─── Return structured ────┘
└─────────────┘
      │ extracted data
      ▼
┌─────────────┐
│ S4: Confirm │ ──── Display fields ────▶ User reviews
│     UI      │ ◀─── User edits/confirms ─┘
└─────────────┘
      │ confirmed data
      ├──────────────────┬─────────────────┐
      ▼                  ▼                 │
┌──────────────┐  ┌──────────────┐         │
│ S5: Email    │  │ S6: Calendar │         │
│   Dispatch   │  │   Creation   │         │
└──────────────┘  └──────────────┘         │
      │                  │                 │
      └────────┬─────────┘                 │
               ▼                           │
        [Report Results]                   │
               │                           │
               ▼                           │
        [Done / Error + Retry]             │
```

---

# PART 3: TESTING

## Test Philosophy

**Builder tests everything before delivery.**
**Buyer provides nothing until deployment.**
**All tests use synthetic data.**

---

## Synthetic Test Data

### Test Audio Files

Builder creates these recordings (or uses text-to-speech):

| ID | Audio Content | Expected Extraction |
|----|---------------|---------------------|
| A1 | "Met with John Smith today. He's a new client, needs help with his small business taxes. Sarah will handle this account. Let's check in on January 15th to see how it's going." | summary: ~taxes, new client; assignee: Sarah; date: Jan 15 |
| A2 | "Quick intake. Client is Jane Doe, referred by her brother. Complex situation with multiple properties. I want Mike on this one. Follow up end of next week." | summary: ~properties, referral; assignee: Mike; date: [calculated] |
| A3 | "Walked through the client's situation. They need quarterly filings set up. Check back in two weeks." | summary: ~quarterly filings; assignee: null (not mentioned); date: [calculated] |
| A4 | "New client meeting. Assign to the usual person. I'll check in soon." | summary: ~new client; assignee: null (ambiguous); date: null (ambiguous) |
| A5 | [silence or noise] | summary: null; assignee: null; date: null |
| A6 | "Client needs bookkeeping. Both Sarah and Mike were discussed but Sarah will be primary. Check in January 20th at 2pm." | summary: ~bookkeeping; assignee: Sarah (Mike in alternatives); date: Jan 20 2pm |

### Test Staff List

```
[
  { name: "Sarah Johnson", email: "sarah@testfirm.com" },
  { name: "Mike Chen", email: "mike@testfirm.com" },
  { name: "Lisa Park", email: "lisa@testfirm.com" }
]
```

### Test Configuration

```
{
  email: {
    donEmail: "don@testfirm.com",
    assigneeEmails: [see staff list],
    additionalRecipients: ["office@testfirm.com"]
  },
  calendar: {
    provider: "google",
    calendarId: "test-calendar-id",
    credentials: [test credentials],
    defaultEventTime: "09:00"
  },
  clientNameField: true
}
```

---

## Test Cases

### Unit Tests (per component)

**S1: Recording UI**

| Test | Action | Expected |
|------|--------|----------|
| T1.1 | Load page | Start button visible, no errors |
| T1.2 | Click start (permission granted) | Recording indicator appears, timer starts, pause + stop buttons visible |
| T1.3 | Click start (permission denied) | Error message displayed, remains in idle |
| T1.4 | Click pause while recording | Timer freezes, "Paused" indicator shown, resume + stop buttons visible |
| T1.5 | Click resume while paused | Timer resumes, recording indicator returns, pause + stop buttons visible |
| T1.6 | Click stop after 5 seconds | Recording stops, audio file exists, processing begins |
| T1.7 | Click stop while paused | Recording stops, audio file exists, processing begins |
| T1.8 | Pause, resume, pause, stop | Audio chunks concatenated, single file produced |
| T1.9 | Click stop after 1 second | Recording stops, short audio accepted, processing begins |
| T1.10 | Simulate 60+ minute recording | Auto-stop at limit, audio file exists |

**S2: Transcription**

| Test | Input | Expected |
|------|-------|----------|
| T2.1 | Audio file A1 | Transcript contains "John Smith", "Sarah", "January 15" |
| T2.2 | Audio file A5 (silence) | Empty transcript returned, no error |
| T2.3 | Corrupted audio file | Error returned, retry available |
| T2.4 | Service timeout simulation | Retry occurs, error after 3 failures |

**S3: Extraction**

| Test | Input | Expected |
|------|-------|----------|
| T3.1 | Transcript from A1 | summary: present, assignee: "Sarah", date: Jan 15 |
| T3.2 | Transcript from A3 (no assignee) | assignee: null, confidence: none |
| T3.3 | Transcript from A4 (ambiguous) | assignee: null, date: null |
| T3.4 | Transcript from A6 (multiple names) | assignee: "Sarah", alternatives: ["Mike"] |
| T3.5 | Empty transcript | All fields null, all confidence "none" |
| T3.6 | Transcript with "next Tuesday" | Date calculated correctly relative to test date |

**S4: Confirmation UI**

| Test | Setup | Action | Expected |
|------|-------|--------|----------|
| T4.1 | Load with A1 extraction | View | All fields populated, high confidence shown |
| T4.2 | Load with A3 extraction | View | Assignee field highlighted as required |
| T4.3 | Load with all fields | Click confirm | Button enabled, processing starts |
| T4.4 | Load with missing assignee | Click confirm | Button disabled |
| T4.5 | Edit assignee to "Mike" | Save edit | Email updates to mike@testfirm.com |
| T4.6 | Enter date in past | Save | Warning displayed, confirm still possible |
| T4.7 | Click confirm twice | Second click | No effect, button disabled after first |

**S5: Email Dispatch**

| Test | Input | Expected |
|------|-------|----------|
| T5.1 | Valid confirmed data, all recipients valid | 3 emails sent (assignee, Don, additional) |
| T5.2 | One invalid email in recipients | 2 emails sent, 1 failure reported |
| T5.3 | Service unavailable | Retry 3x, then error displayed |
| T5.4 | Verify email content | Emails contain summary, assignee, date, correct formatting |

**S6: Calendar Creation**

| Test | Input | Expected |
|------|-------|----------|
| T6.1 | Valid confirmed data, valid calendar | Event created with correct title, date, time |
| T6.2 | No time specified | Event created at default time (9:00 AM) |
| T6.3 | Invalid credentials | Error displayed, retry available |
| T6.4 | Verify event content | Description contains summary, assignee, client name |

---

### Integration Tests (end-to-end)

| Test | Scenario | Expected |
|------|----------|----------|
| E2E-1 | Full flow with A1 audio | All steps complete, emails sent, calendar event created |
| E2E-2 | Full flow with A3 audio (missing assignee) | Stops at S4, user must fill assignee, then completes |
| E2E-3 | Full flow with A5 audio (silence) | Stops at S4, all fields empty, user fills manually, completes |
| E2E-4 | Full flow with user edits at S4 | User changes all fields, final outputs reflect edits |
| E2E-5 | Email failure, retry succeeds | Emails fail, user retries, emails send |
| E2E-6 | Calendar failure, retry succeeds | Calendar fails, user retries, event created |
| E2E-7 | Both email and calendar fail | Both failures reported, both can be retried independently |

---

### Performance Tests

| Test | Criteria |
|------|----------|
| P1 | S2 (transcription) completes in < 60 seconds for 5-minute audio |
| P2 | S3 (extraction) completes in < 30 seconds |
| P3 | S5 (email) completes in < 10 seconds |
| P4 | S6 (calendar) completes in < 10 seconds |
| P5 | Full flow (stop recording → all outputs complete) < 5 minutes |

---

## Test Evidence

Builder documents results before delivery:

```
Test Run: [Date]
Environment: [Staging URL]

Unit Tests:
- T1.1: PASS
- T1.2: PASS
- T1.3: PASS
...

Integration Tests:
- E2E-1: PASS
- E2E-2: PASS
...

Performance Tests:
- P1: PASS (43 seconds)
- P2: PASS (12 seconds)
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
# Don's Intake Tool - Phase 1

# === REQUIRED AT DEPLOYMENT ===

email:
  # Don's email address - receives intake summaries
  donEmail: ""  # e.g., "don@cpafirm.com"
  
  # Email service credentials
  service: ""  # "sendgrid" | "mailgun" | "ses" | "smtp" | "resend"
  apiKey: ""   # API key for service, or SMTP credentials object
  fromAddress: ""  # e.g., "intake@cpafirm.com"
  fromName: ""     # e.g., "Don's Intake Tool"

calendar:
  # Calendar service
  provider: ""  # "google" | "outlook"
  
  # For Google:
  googleCredentials: {}  # OAuth credentials object
  googleCalendarId: ""   # Calendar ID to create events on
  
  # For Outlook:
  outlookCredentials: {}  # OAuth credentials object
  outlookCalendarId: ""   # Calendar ID

staff:
  # List of staff members who can be assigned clients
  # If empty, assignee is free-text entry
  members:
    - name: ""
      email: ""
    # - name: ""
    #   email: ""

# === OPTIONAL ===

notifications:
  # Additional people to notify on each intake (besides Don and assignee)
  additionalRecipients: []
    # - "office@cpafirm.com"
    # - "manager@cpafirm.com"

defaults:
  # Default check-in time if none specified
  checkInTime: "09:00"  # 24-hour format
  
  # Default event duration in minutes
  eventDuration: 30
  
  # Time zone for calendar events
  timeZone: "America/New_York"

features:
  # Ask for client name before recording?
  clientNameField: true
  
  # Allow multiple assignees? (Phase 1: false)
  multipleAssignees: false
```

---

## Deployment Checklist

Builder completes this with buyer at deployment:

```
Deployment Date: ___________
Deploying to: ___________

[ ] 1. Email Configuration
    - Don's email: ___________
    - Email service: ___________
    - API key: configured
    - From address: ___________
    - Test email sent: [ ] PASS / [ ] FAIL

[ ] 2. Calendar Configuration
    - Provider: ___________
    - Credentials: configured
    - Calendar ID: ___________
    - Test event created: [ ] PASS / [ ] FAIL

[ ] 3. Staff List
    - Number of staff: ___________
    - All emails valid: [ ] YES / [ ] NO
    - Staff list entered: [ ] COMPLETE

[ ] 4. Additional Recipients
    - Recipients configured: [ ] YES / [ ] NONE
    - Test emails sent: [ ] PASS / [ ] N/A

[ ] 5. Defaults Confirmed
    - Check-in time: ___________
    - Event duration: ___________
    - Time zone: ___________

[ ] 6. End-to-End Verification
    - Full flow test in production: [ ] PASS / [ ] FAIL
    - Don can access UI: [ ] YES / [ ] NO
    - Don completed test recording: [ ] YES / [ ] SKIPPED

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
- 30 minutes for deployment walkthrough

---

## Compare

After deployment, verify against Outcomes:

| Outcome | Met? | Evidence |
|---------|------|----------|
| O1: Recording interface exists | | URL accessible, start/stop functional |
| O2: Produces summary, assignee, check-in | | Screenshots of S4 UI with extracted data |
| O3: Parties receive notifications | | Email receipts in inboxes |
| O4: Check-in on calendar | | Screenshot of calendar event |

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

**Phase 2 implications:**
- 

---

# PART 6: BOUNDARIES

## In Scope (Phase 1)

- Single intake meeting → single output package
- Web-based UI (desktop browser, mobile browser)
- Audio recording from device microphone
- Transcription via third-party service
- Extraction via LLM
- User confirmation/editing before actions
- Email notifications (assignee, Don, optional others)
- Single calendar event on Don's calendar
- Configuration via YAML/JSON
- Builder-side testing with synthetic data

## Out of Scope (Phase 1)

- Mobile native app
- General meeting notes (non-intake)
- Multiple calendar events per intake
- Historical search / archive queries
- Editing after confirmation sent
- Multiple simultaneous recordings
- Offline functionality
- Audio file upload (must record live)
- Integration with existing CRM/practice management
- Automatic staff matching (beyond name extraction)
- Multi-language support

---

# PART 7: NEXT MOVE

## If Phase 1 Passes

Phase 2 scope:
- Add "Meeting Notes" mode (general meetings, no assignment required)
- Searchable archive of past meetings
- Regeneratable summaries (re-run with different prompts)
- Optional: audio upload (not just live recording)

## If Phase 1 Fails

Identify failure point:
- If Outcome O1 failed → fix recording UI
- If Outcome O2 failed → fix transcription or extraction
- If Outcome O3 failed → fix email dispatch
- If Outcome O4 failed → fix calendar integration

Retest against same Verify criteria. Do not expand scope until Phase 1 passes.

---

# APPENDIX A: GLOSSARY

| Term | Definition |
|------|------------|
| Intake meeting | Initial meeting with a new client to understand their needs and assign a staff member |
| Assignee | Staff member responsible for the client |
| Check-in | Don's follow-up meeting/event to review client status |
| Transcript | Text version of recorded audio |
| Extraction | Process of identifying structured data (summary, assignee, date) from unstructured text |
| Confirmation | User review and approval of extracted data before actions are taken |

---

# APPENDIX B: EXECUTION PLATFORM

## Platform: n8n

**Why n8n:**
- Single platform for entire backend pipeline
- Native nodes for OpenAI (transcription, extraction), email, calendar
- No dependency on external workflow builders
- Add features by adding nodes — no platform changes
- Self-hostable or cloud-hosted
- MCP support for future integrations

**Architecture:**

```
┌─────────────────────────────────────────────────────────────────────┐
│                         SYSTEM ARCHITECTURE                         │
└─────────────────────────────────────────────────────────────────────┘

┌──────────────┐      ┌──────────────────────────────────────────────┐
│   Frontend   │      │                   n8n                        │
│   (Web UI)   │─────▶│                                              │
│              │      │  ┌─────────┐  ┌─────────┐  ┌─────────┐      │
│  - Record    │      │  │ OpenAI  │  │ OpenAI  │  │ Gmail/  │      │
│  - Confirm   │      │  │Transcribe│─▶│ Extract │─▶│ Outlook │      │
│  - Display   │      │  └─────────┘  └─────────┘  └─────────┘      │
│              │      │                                    │         │
└──────────────┘      │                             ┌──────▼──────┐  │
                      │                             │  Calendar   │  │
                      │                             │   (Google/  │  │
                      │                             │   Outlook)  │  │
                      │                             └─────────────┘  │
                      └──────────────────────────────────────────────┘
```

**n8n Workflow Structure:**

1. **Webhook Trigger** — receives audio file + metadata from frontend
2. **OpenAI Node (Transcription)** — audio → transcript
3. **OpenAI Node (Extraction)** — transcript → summary, assignee, check-in
4. **Respond to Webhook** — return extracted data to frontend for confirmation
5. **Webhook Trigger (Confirmation)** — receives confirmed data
6. **Gmail/Outlook Node** — send emails
7. **Google Calendar/Outlook Calendar Node** — create event

**Required n8n Nodes:**
- Webhook (built-in)
- OpenAI (community/official)
- Gmail or Microsoft Outlook
- Google Calendar or Microsoft Outlook Calendar
- HTTP Request (for any custom integrations)

---

# APPENDIX C: OPERATING COSTS

## Pricing Basis (January 2026)

All costs based on OpenAI API pricing. Updated models only.

---

## Transcription Costs

| Model | Cost/Minute | Cost/Hour |
|-------|-------------|-----------|
| Whisper | $0.006 | $0.36 |
| GPT-4o Transcribe | $0.006 | $0.36 |
| GPT-4o Transcribe + Diarization | $0.006 | $0.36 |
| GPT-4o Mini Transcribe | $0.003 | $0.18 |

**Recommendation:** GPT-4o Mini Transcribe — half price, sufficient for clear meeting audio.

**Note:** OpenAI has a 25MB file limit per request. For meetings over ~90 minutes at high quality, audio must be chunked. n8n handles this automatically.

---

## LLM Costs (Extraction)

| Model | Input/1M Tokens | Output/1M Tokens | Cached Input |
|-------|-----------------|------------------|--------------|
| GPT-5.2 | $1.75 | $14.00 | $0.175 |
| GPT-5 | $1.25 | $10.00 | $0.125 |
| GPT-5 Mini | $0.25 | $2.00 | $0.025 |
| GPT-5 Nano | $0.05 | $0.40 | $0.005 |

**1-hour meeting produces:**
- ~9,000 words spoken
- ~12,000 tokens transcript
- ~500 tokens output (summary + structured data)

| Model | Input Cost | Output Cost | Total |
|-------|------------|-------------|-------|
| GPT-5.2 | $0.022 | $0.007 | $0.03 |
| GPT-5 | $0.016 | $0.005 | $0.02 |
| GPT-5 Mini | $0.003 | $0.001 | $0.004 |
| GPT-5 Nano | $0.0006 | $0.0002 | $0.001 |

**Recommendation:** GPT-5 Mini — $0.004 per meeting, more than capable for extraction.

---

## Email & Calendar

No token cost. Direct API calls via n8n nodes to Gmail/Outlook/Google Calendar.

**Potential costs:**
- Google Workspace: Already included if Don has it
- Microsoft 365: Already included if Don has it
- Third-party email service (SendGrid, etc.): Free tier covers low volume

---

## Platform Costs (n8n)

| Option | Monthly Cost | Notes |
|--------|--------------|-------|
| n8n Cloud Starter | ~$20 | 2,500 executions/month |
| n8n Cloud Pro | ~$50 | 10,000 executions/month |
| Self-hosted (VPS) | ~$5-15 | Unlimited executions, you manage server |
| Self-hosted (home server) | ~$0 | If you have existing hardware |

**Recommendation:** Start with n8n Cloud Starter ($20/month). Migrate to self-hosted later if volume increases.

---

## Total Cost Per Meeting

### Configuration Options

| Config | Transcription | Extraction | Per Meeting |
|--------|---------------|------------|-------------|
| **Budget** | GPT-4o Mini Transcribe | GPT-5 Nano | **$0.18** |
| **Balanced** | GPT-4o Mini Transcribe | GPT-5 Mini | **$0.18** |
| **Premium** | GPT-4o Transcribe | GPT-5 | **$0.38** |
| **Frontier** | GPT-4o Transcribe | GPT-5.2 | **$0.39** |

**Recommendation:** Balanced config. Transcription is the cost driver; extraction model barely matters at this scale.

---

## Monthly Operating Cost Estimates

### API Costs Only

| Meetings/Month | Budget | Balanced | Premium |
|----------------|--------|----------|---------|
| 10 | $1.80 | $1.84 | $3.80 |
| 25 | $4.50 | $4.60 | $9.50 |
| 50 | $9.00 | $9.20 | $19.00 |
| 100 | $18.00 | $18.40 | $38.00 |

### Total Monthly Cost (API + Platform)

| Meetings/Month | Balanced + n8n Cloud | Balanced + Self-Hosted |
|----------------|----------------------|------------------------|
| 10 | ~$22 | ~$12 |
| 25 | ~$25 | ~$15 |
| 50 | ~$29 | ~$19 |
| 100 | ~$38 | ~$28 |

---

## Cost Comparison: Current vs. New

### Current State (Secretary in Meeting)

| Item | Estimated Cost |
|------|----------------|
| Secretary time (1 hr meeting + 30 min admin) | ~$30-50/meeting |
| Opportunity cost (secretary unavailable) | Variable |

### New State (Automated)

| Item | Cost |
|------|------|
| API + Platform | ~$0.20-0.40/meeting |
| Don's time (2 min to confirm) | Negligible |

**Savings per meeting:** ~$30-50
**Savings per month (25 meetings):** ~$750-1,250
**Payback period:** Immediate

---

## Hard Limit: Meeting Duration

**Maximum meeting length:** 60 minutes (configurable)

If meeting exceeds limit:
- Recording auto-stops at 60 minutes
- User notified: "Recording limit reached"
- Existing audio processed normally

**Why 60 minutes:**
- Keeps costs predictable
- Covers 95%+ of intake meetings
- Can be extended if needed (just increases cost proportionally)

---

## Cost Controls

### Built into the system:
- Recording duration limit (default: 60 min)
- Single transcription per recording (no re-runs)
- Single extraction per recording (no re-runs)
- Email/calendar executions capped at confirmation

### Monitoring:
- n8n tracks executions
- OpenAI dashboard tracks token usage
- Monthly spend alerts (set in OpenAI)

---

**End of MOVE Package**
