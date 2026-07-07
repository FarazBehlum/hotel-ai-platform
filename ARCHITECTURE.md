# Architecture

Reflects what's actually built and tested, not aspirational planning. Update
this only when something real changes.

## Stack (confirmed, no longer tentative)

- **Voice platform:** VAPI (vapi.ai)
- **Assistant name / voice persona:** Savannah (voice ID: Savannah, built-in VAPI voice)
- **LLM:** Claude (Anthropic), via VAPI
- **Telephony:** Currently a free VAPI phone number. Free VAPI numbers are
  documented to cap outbound calls at 10 per day per organization, which
  would include call transfers (a transfer is an outbound call leg to the
  destination number). This is a *suspected* explanation for an unresolved
  transfer bug, not a confirmed root cause — see ASSUMPTIONS.md and
  OPEN_QUESTIONS.md.
- **PMS integration:** Not yet connected. Opera Cloud is the target; see
  OPEN_QUESTIONS.md for the integration path decision.
- **Hotel knowledge base:** Inline in the system prompt (see
  `configs/wisconsin_union/system_prompt.md`), not a separate retrieval layer.
  Deliberate choice — see DECISIONS.md.

## System prompt architecture

The entire assistant behavior lives in a single system prompt, structured into
named sections (GREETING, AUTHENTICATION, RESERVATION CANCELLATION, NEW
RESERVATION REQUESTS, MODIFY EXISTING RESERVATION, HOTEL KNOWLEDGE, LOCAL
RECOMMENDATIONS, EMERGENCY ESCALATION, SAFETY, etc.). This is intentional for
the demo phase — see DECISIONS.md re: deferring a tool-calling / knowledge-base
architecture until after demo validation.

Current file: `configs/wisconsin_union/system_prompt.md`

## Mock data pattern

Reservation and guest-profile data is hardcoded directly into the system
prompt as structured lists (`RESERVATION LOOKUP DATA`, `RETURNING GUEST
PROFILES`), simulating what a real PMS lookup would return. Notably:

- Cancellation-window eligibility (whether a reservation falls within the
  24-hour no-charge cancellation cutoff) is **pre-computed and baked into the
  mock data** as a flag (e.g., "Cancellation window: WITHIN 24 HOURS"),
  rather than asking the model to calculate it live from today's date. Live
  date-math by the LLM was tested and found unreliable — see DECISIONS.md.

## Date awareness

VAPI's dynamic variable syntax is used to inject the actual current date into
the prompt at call time, in the hotel's local timezone:

```
{{"now" | date: "%A, %B %d, %Y", "America/Chicago"}}
```

This solved an early bug where the assistant defaulted to an incorrect
internal sense of the current date.

## Call transfer (emergency escalation)

- A `transferCall` tool is configured in VAPI, pointed at a phone number
  (currently a personal test number used for verifying the transfer
  mechanism — **must be replaced with the appropriate hotel destination
  before any real pilot**, see ASSUMPTIONS.md).
- Transfer mode: **Blind transfer** (chosen over warm transfer — see
  DECISIONS.md).
- The system prompt explicitly instructs the model never to *say* it's
  transferring unless it is actually invoking the tool, and includes a
  fallback (take name + callback number) if the transfer fails.
- Destination number is stored in correct E.164 format (`+1XXXXXXXXXX`) and
  this has been verified in the VAPI dashboard.
- **Status: unresolved.** As of the last test, the transfer tool reports
  successful invocation (`call.in-progress.error-transfer-failed` in one
  instance), but the destination phone has not actually rung across multiple
  attempts, including on a later attempt where a suspected daily-limit reset
  should have applied. Root cause is not yet confirmed — see
  OPEN_QUESTIONS.md. **This must be resolved and verified before relying on
  the emergency escalation path in any real pilot or demo.**

## Known constraints on current architecture

- No live PMS/booking system — all reservation actions are simulated against
  inline mock data.
- No payment/credit card collection anywhere in the flow.
- Authentication is last-name-based only (first name used only to disambiguate
  duplicates), which is a known weakness — see ASSUMPTIONS.md.
- Free VAPI phone number has a documented 10-outbound-calls/day limit that
  would affect transfer testing volume — see notes above about this being a
  suspected but unconfirmed contributor to current transfer issues.
