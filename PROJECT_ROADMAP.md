# Roadmap

## Current phase
Demo hardening — core conversation flows are built and validated through
multiple rounds of real test calls. Remaining work before this is
pilot-ready: confirm the emergency transfer path works end-to-end on a real
call, then move toward pilot outreach.

## Phases
- [x] Concept + system prompt + pitch doc
- [x] VAPI account + first working voice call
- [x] Demo script finalized (cancellation flow + Madison recs) — expanded
      well beyond the original scope: new reservations, modifications,
      returning-guest recognition, emergency escalation, and a real Madison
      restaurant knowledge base, all validated via test calls
- [ ] Confirm call transfer actually connects end-to-end (unresolved: the
      transfer tool reports successful invocation but the destination phone
      hasn't rung across multiple test attempts; root cause not yet
      identified — see OPEN_QUESTIONS.md)
- [~] First pilot hotel conversation — outreach conversations with the hotel
      have started. Savannah has not been demoed to them yet, and is not
      handling any real guest calls.
- [ ] Seed conversations / advisor outreach

## Deferred to later phases (see OPEN_QUESTIONS.md and DECISIONS.md)
- Opera Cloud PMS integration (OHIP or middleware path, pending confirmation
  of which Opera deployment the hotel runs)
- Extracting mock data into a real tool-calling layer
- Warm transfer upgrade for emergency escalation
- Importing a real phone number via Twilio to remove outbound call limits
