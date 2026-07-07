# Open Questions

Revisit before starting each new phase. Delete once resolved (the answer
belongs in DECISIONS.md, not here).

- **[High priority, blocks pilot]** Why isn't the emergency call transfer
  actually connecting? The `transferCall` tool reports successful invocation
  in VAPI's logs, and the destination number is stored in correct E.164
  format, but the destination phone has not rung across multiple test
  attempts. Suspected but unconfirmed contributors: the free VAPI phone
  number's documented 10-outbound-calls/day cap, or a carrier-side
  issue with the specific destination. Next step: check the detailed error
  code from the most recent failed transfer in the VAPI call log (beyond
  just "transfer failure" — the sub-reason code), and if inconclusive,
  eliminate the free-number variable by importing a real number via Twilio
  or another supported provider.
- Does the Wisconsin Union Hotel run Opera Cloud or an on-premise Opera
  deployment? This determines the integration path (OHIP if Cloud, a
  middleware layer like Hapi Cloud or Chift if on-premise) — needs to be
  confirmed before designing the real PMS integration.
- Can Faraz's prior Opera Cloud account access from previous employment
  actually be used for a sandbox/dev integration, or does it need to be
  requested fresh through the hotel?
- When should mock reservation/guest data be extracted into a real
  tool-calling layer instead of staying inline in the system prompt? Likely
  answer: as part of the Opera integration phase itself, since the real tool
  schema will be shaped by Opera's actual API responses — but worth
  confirming this is still the right call once that phase starts.
- Should the project import a real phone number via Twilio now (to remove
  the 10-outbound-calls/day cap on the free VAPI number), or is that safe to
  defer until closer to a real pilot?
- Should Blind Transfer be upgraded to Warm Transfer once the basic transfer
  mechanism is confirmed reliable? Worth revisiting specifically for the
  emergency escalation case, where handoff context ("guest is locked out")
  landing with the front desk before they answer is a real quality
  improvement — contingent on the phone number being Twilio-provisioned,
  since warm transfer isn't available on all telephony setups.
- Is mailing address collection still needed in the new-reservation flow once
  real Opera Cloud integration exists, or was it only relevant to the current
  simulated/manual front-desk handoff process?
- At what point does hard-coded hotel knowledge (room rates, restaurant
  hours, amenities) need to move from inline prompt text to an external,
  more easily updatable knowledge source, so it doesn't silently go stale?
