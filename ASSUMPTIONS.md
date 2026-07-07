# Assumptions

Things believed true but not yet verified. Move to DECISIONS.md once
confirmed, or strike through and note why once disproven.

- The current call-transfer destination number is a personal test number, not
  the hotel's actual front desk line. This must be replaced with a real
  destination before any real pilot conversation or live demo where a real
  transfer might be expected to reach actual hotel staff.
- The current VAPI phone number is a free/trial number, which is documented
  to cap outbound calls (including call transfers) at 10 per day per
  organization. This is a suspected but unconfirmed contributor to a current
  transfer bug — see OPEN_QUESTIONS.md. Importing a real number via Twilio
  (or another supported provider) would remove this limit and eliminate it
  as a variable in transfer debugging.
- Faraz has prior Opera Cloud PMS access from previous employment at this
  property. It's assumed this could potentially be used for a sandbox/dev
  integration when the project reaches the Opera integration phase — this
  needs to be confirmed (access may not carry over, or may be
  restricted/expired) before relying on it in planning.
- It's assumed the Wisconsin Union Hotel's actual Opera deployment type (Opera
  Cloud vs. on-premise Opera) determines which integration path is correct
  (OHIP vs. middleware like Hapi Cloud/Chift) — this hasn't been confirmed yet
  and is a blocking question before designing the real integration (see
  OPEN_QUESTIONS.md).
- Room rates, hours, and local restaurant information in the system prompt
  are believed accurate as of when they were gathered, but are the kind of
  detail most likely to go stale — worth a periodic re-check before treating
  them as reliable for a real pilot conversation.
