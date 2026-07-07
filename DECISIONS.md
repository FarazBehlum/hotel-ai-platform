# Decisions Log

Append-only. Each entry: what was decided, why, and what was traded off.
Don't edit old entries — if a decision changes, add a new entry that
supersedes it and say so.

## Format
### [Date] Decision title
- Decision:
- Why:
- Alternatives considered:
- Supersedes: (link to earlier entry, if any)

---

### [2026-07-07] Assistant renamed from "Bucky" to "Savannah"
- Decision: The in-product voice assistant name was changed to match the VAPI
  TTS voice actually being used ("Savannah"), so the name the guest hears and
  the name used in documentation are consistent.
- Why: Using a mismatched name (voice says "Savannah" but docs/prompt said
  "Bucky") would be confusing once shared externally. Renaming now, before
  more material is built around the old name, is cheap.
- Alternatives considered: Keep "Bucky" as an internal/project codename,
  separate from the guest-facing voice name. Rejected for now to avoid
  maintaining two names for the same thing; can be revisited if there's a
  reason to keep "Bucky" as a project/brand name distinct from the assistant's
  spoken identity.

### [2026-07-07] Blind transfer chosen over warm transfer
- Decision: Use Blind Transfer mode for the emergency escalation `transferCall`
  tool, not Warm Transfer.
- Why: The hotel front desk is staffed 24/7, so a live person reliably answers
  — warm transfer's main benefit (giving context to an uncertain receiver)
  matters less here. Warm transfer also only works on Twilio-based telephony,
  adds more moving parts (summary generation, timeout handling), and the
  priority right now is proving the basic transfer mechanism works reliably
  before layering in a nicer handoff experience.
- Alternatives considered: Warm transfer with a call summary. Deferred, not
  rejected — worth revisiting once blind transfer is confirmed reliable,
  especially for emergency calls where "guest is locked out" landing with
  the front desk before they say hello is a real quality improvement.

### [2026-07-07] Cancellation-window status pre-computed in mock data, not calculated live
- Decision: Each mock reservation includes an explicit "Cancellation window"
  flag (e.g., "OK to cancel, no charge" or "WITHIN 24 HOURS") rather than
  instructing the model to compare the reservation's arrival date to today's
  date at call time.
- Why: Live testing showed the model was unreliable at real-time date
  arithmetic during a voice call (a reservation within the 24-hour window was
  cancelled without any warning, because the comparison wasn't actually being
  computed correctly). Removing the need for the model to calculate anything
  and instead reading a pre-determined status flag fixed this completely in
  follow-up testing.
- Alternatives considered: Instructing the model to "compare today's date to
  the arrival date" in the prompt. Tried first, failed in testing.
- Known tradeoff: The mock reservation used to demo the "within 24 hours"
  branch (Kowalski) has a fixed arrival date, which will drift into the past
  over time. This needs to be manually refreshed before each demo of that
  branch. Not a hidden weakness — noted explicitly at the top of
  `configs/wisconsin_union/system_prompt.md` — and only affects the mock
  data phase. Goes away entirely once a real PMS is connected and reservation
  data comes from live queries.

### [2026-07-07] Credit card / payment collection stays disabled for new reservations
- Decision: The new-reservation intake flow collects name, dates, guest count,
  email, phone, and mailing address — but explicitly does NOT collect payment
  or credit card information, reaffirming the existing constraint from
  CONSTRAINTS.md.
- Why: A real front-desk process description included asking for card info at
  booking time, which would have reversed an existing, deliberate demo-phase
  constraint. Chose to keep payment collection disabled rather than expand
  scope, since there's no secure handling infrastructure for this in the demo.
- Supersedes: N/A — reaffirms the original constraint in CONSTRAINTS.md rather
  than changing it.

### [2026-07-07] Mailing address kept in new-reservation flow
- Decision: Mailing address collection stays in the new-reservation flow,
  despite being slower and more error-prone to collect verbally than other
  fields.
- Why: This matches the hotel's actual real-world front-desk process, and the
  assistant is explicitly gathering information for the front desk team to
  finalize — not completing a live booking — so matching the real intake
  process end-to-end is more valuable than trimming it for voice-call brevity.
- Alternatives considered: Dropping mailing address, or asking only if a
  physical mailing is actually needed. Rejected for now; may revisit once real
  Opera Cloud integration clarifies whether it's actually used downstream.

### [2026-07-07] Returning-guest profile check simulated via mock data
- Decision: Added a small `RETURNING GUEST PROFILES` mock dataset so the
  assistant can simulate checking whether a caller has an existing guest
  profile (used for the "have you stayed with us before" flow), rather than
  skipping this step entirely or claiming a live PMS lookup that doesn't
  exist.
- Why: This mirrors a real step in the hotel's actual reservation process
  (checking for an existing profile) without pretending Opera Cloud is
  connected. Consistent with the existing pattern of using mock data to
  demo real workflows honestly.
- Alternatives considered: Skip the "returning guest" question in the demo
  entirely. Rejected — it's a meaningful, low-cost way to demonstrate
  personalization (e.g., applying a Wisconsin Union member discount
  automatically) that a real hotel stakeholder would want to see.

### [2026-07-07] Evaluated and deferred: Pipecat (open-source voice AI framework)
- Decision: Continue building on VAPI; do not migrate to Pipecat at this
  stage.
- Why: Pipecat offers deeper pipeline control (custom STT/LLM/TTS wiring) but
  requires code changes for every conversation-logic update, versus VAPI's
  dashboard-based iteration. The project is still in active prompt-tuning
  discovery mode (several real bugs fixed via fast dashboard iteration this
  week alone) — the managed-platform tradeoff is correct at this stage.
  Reusable across either platform regardless: the system prompt and business
  logic itself, since only the orchestration/transport layer would need
  rewriting if migrating later.
- Alternatives considered: Migrating now. Rejected as premature — revisit once
  a validated pilot exists and specific limitations (latency, cost at volume,
  or deep custom Opera integration logic) actually become a bottleneck.

### [2026-07-07] Evaluated and deferred: OHIP / Hapi Cloud / Chift / n8n / Supabase stack for Opera integration
- Decision: Do not adopt this stack now. Logged for future reference only.
- Why: This is a legitimate future integration approach (OHIP if the hotel
  runs Opera Cloud, middleware like Hapi Cloud/Chift if on-premise Opera), but
  adopting it now — while still hand-tuning a single system prompt for
  conversation quality — would be premature infrastructure investment before
  even confirming which Opera deployment the hotel actually runs.
- Alternatives considered: Building this now to "future-proof" the
  architecture. Rejected as scope creep — see OPEN_QUESTIONS.md for the
  follow-up items to revisit when Opera integration actually becomes the
  active roadmap phase.

### [2026-07-07] Evaluated and deferred: extracting mock data into a tool-calling layer
- Decision: Keep reservation and guest-profile mock data inline in the system
  prompt for now, rather than extracting it into a callable tool/function
  (e.g., `searchReservation()`).
- Why: Tool-calling infrastructure is real, separate engineering work
  (defining schemas, wiring a backend, testing tool-call reliability) that
  would compete for attention with the conversation-quality tuning still
  actively in progress. The claimed benefit of "prompt never changes when
  Opera is connected" doesn't fully hold either, since the real tool schema
  will be shaped by Opera's actual API response format once that integration
  happens — so some rework is unavoidable either way.
- Alternatives considered: Building the tool layer now. Rejected as premature;
  revisit as part of the Opera integration phase specifically.
