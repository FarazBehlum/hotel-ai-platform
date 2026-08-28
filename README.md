# Hotel AI Platform

AI voice assistant for hotel front desk operations. Automates repetitive
inbound call handling so front desk staff can focus on guests in front of
them.

The voice assistant is named **Savannah** (matching the VAPI TTS voice
used). It is configured for the Wisconsin Union Hotel & Club Suites in
Madison, WI — the first pilot target.

**Status.** Core conversation flows are built and validated through multiple
rounds of real test calls. Not yet running live at a hotel; outreach
conversations have started. One known blocker — emergency call transfer does
not complete end-to-end — is unresolved and tracked in
[OPEN_QUESTIONS.md](./OPEN_QUESTIONS.md).

**Built with.** [VAPI](https://vapi.ai) for voice orchestration and
telephony, Claude as the LLM, and a single structured system prompt holding
the entire assistant behavior. No PMS integration yet — reservation and
guest data are mock data embedded in that prompt.

## Demo

A recorded call with Savannah, walking through the flows described below.

https://github.com/user-attachments/assets/15cf074b-e21c-4925-9569-0cd517c3516b


## What Savannah does

Savannah answers inbound calls to the hotel and handles the calls a
front-desk agent would otherwise take, one at a time. Specifically:

- **Cancels existing reservations**, including handling cases where a guest
  has multiple bookings under the same last name (common surnames or
  accidental duplicate bookings). Cancellations within the 24-hour no-charge
  window are escalated to a human rather than processed autonomously, since
  waiving a no-show charge is a judgment call.
- **Takes new reservation details** and passes them to the front desk to
  finalize (name, dates, guest count, email, phone, mailing address).
  Savannah doesn't actually book anything or claim to — she's an intake
  step, not a booking engine, since credit card processing is deliberately
  disabled for this demo.
- **Recognizes returning guests** by checking against a small profile
  dataset, welcomes them by name, and applies Wisconsin Union member
  discounts automatically when applicable.
- **Takes reservation modification requests** (date changes, add-a-night,
  etc.) and routes them to the front desk with the caller's callback info.
- **Answers hotel questions** from a bounded knowledge base: parking, WiFi,
  room rates, check-in/check-out policy, pet policy, amenities,
  accessibility, and more.
- **Recommends local restaurants and attractions** in Madison based on what
  the guest is actually looking for — asks clarifying questions (cuisine,
  budget, casual vs. date night, neighborhood) before making suggestions,
  drawing on a curated list of real Madison places rather than
  freelancing.
- **Escalates emergencies immediately** (lockouts, safety concerns, medical
  issues, distress) — drops any in-progress workflow and connects the
  caller to live staff via VAPI's call transfer tool. (Note: the transfer
  connection itself is currently unresolved — see below.)

Everything else — payment processing, live PMS bookings, group bookings,
event space reservations — Savannah deliberately hands off to a human
rather than guessing.

## How it's built

Savannah runs on VAPI (voice orchestration and telephony), with Claude as
the LLM. The entire assistant behavior lives in a single, structured
system prompt at `configs/wisconsin_union/system_prompt.md`. Mock
reservation and guest-profile data is embedded directly in that prompt for
now — the plan is to swap this out for a real Opera Cloud PMS integration
once the demo has been validated with the hotel. See `ARCHITECTURE.md` for
the full picture.

**Operating principle: you're the lead engineer, AI proposes, you merge.**
Every file in this repo exists to support that — nothing here is process for
its own sake.

## Structure
- [`PRODUCT_VISION.md`](./PRODUCT_VISION.md) — what we're building and why
- [`ARCHITECTURE.md`](./ARCHITECTURE.md) — how it's built
- [`DECISIONS.md`](./DECISIONS.md) — why we chose what we chose (append-only log)
- [`CONSTRAINTS.md`](./CONSTRAINTS.md) — hard limits (security, scope, what's explicitly out)
- [`ASSUMPTIONS.md`](./ASSUMPTIONS.md) — things we believe but haven't verified
- [`OPEN_QUESTIONS.md`](./OPEN_QUESTIONS.md) — unresolved stuff, revisit before each phase
- [`PROJECT_ROADMAP.md`](./PROJECT_ROADMAP.md) — what phase we're in
- `configs/` — per-deployment-target configuration (first: wisconsin_union)
  - [`configs/wisconsin_union/system_prompt.md`](./configs/wisconsin_union/system_prompt.md)
    — the live, tested VAPI system prompt for Savannah. This file should stay
    in sync with what's actually deployed in the VAPI dashboard — update here
    whenever the live prompt changes.
- `modules/` — actual code, filled in as built (empty for now: all behavior
  currently lives in the system prompt)

First deployment target: Wisconsin Union Hotel & Club Suites, Madison, WI.

## Current status
Core conversation flows — reservation cancellation, new reservations,
modifications, returning-guest recognition, local recommendations, and hotel
knowledge Q&A — are built and validated through multiple rounds of real
test calls in VAPI.

Emergency escalation *logic* (correctly detecting urgent situations,
dropping other workflows, invoking the transfer tool, and falling back
gracefully) is also validated. Whether the actual call handoff to the
destination phone completes end-to-end is currently unresolved — see
[OPEN_QUESTIONS.md](./OPEN_QUESTIONS.md).

On the pilot itself: outreach conversations with the hotel have started, but
Savannah has not been demoed to them yet and is not handling any real guest
calls. Everything validated so far was validated on test calls placed by the
project.

See [PROJECT_ROADMAP.md](./PROJECT_ROADMAP.md) for what's next.

## License

[MIT](./LICENSE) for the code and documentation in this repository. Hotel
names, rates, policies, and other property-specific details are included for
demonstration purposes and are not covered by it.
