# Constraints

Hard limits — not aspirations, not roadmap items. Things the system must
not do, or must always do, regardless of how a feature request is framed.

- Payment/credit card processing: disabled for demo (security/trust). This
  applies to both the cancellation flow and the new-reservation intake flow.
  No exceptions without a deliberate, documented decision to reverse this.
- Lockouts and other urgent issues: always escalate to live staff, never
  handled autonomously.
- The assistant must never *say* it is transferring, connecting, or
  forwarding a caller unless it is actually invoking the transfer tool in
  that same turn. Announcing an action without performing it is a critical
  failure mode (confirmed via real testing) and is explicitly prohibited in
  the system prompt.
- If a call transfer fails or the destination doesn't answer, the assistant
  must fall back to collecting the caller's name and callback number rather
  than silently continuing as if nothing happened.
- Cancellations within the 24-hour no-charge window must never be processed
  autonomously — the assistant must warn about the potential no-show charge
  and hand off to a human for judgment on whether to proceed.
- Cancellation-window eligibility must be read from pre-computed data, never
  calculated live by the model from the current date (see DECISIONS.md — this
  was tested and found unreliable).
- Mock cancellation confirmations use CXL-XXXXX format, generated internally
  for logging only — never spoken aloud to the caller.
- No live PMS or booking system exists yet. The assistant must never claim to
  have completed, confirmed, or held a real reservation, modification, or
  cancellation beyond what the mock data actually supports.
- Authentication is currently last-name-based only (first name used only to
  disambiguate multiple matches). This is a known, accepted weakness for the
  demo phase — see ASSUMPTIONS.md. Do not attempt to add real second-factor
  authentication without real PMS-backed data to support it.
- English only, for now.
- If the assistant doesn't have an answer covered in its hotel knowledge, it
  must not guess — it should say so and offer to have staff follow up.
