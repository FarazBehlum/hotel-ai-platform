# Hotel AI Platform (Bucky)

AI voice assistant for hotel front desk operations. Automates repetitive
inbound call handling so front desk staff can focus on guests in front of them.

**Operating principle: you're the lead engineer, AI proposes, you merge.**
Every file in this repo exists to support that — nothing here is process for
its own sake.

## Structure
- `PRODUCT_VISION.md` — what we're building and why
- `ARCHITECTURE.md` — how it's built
- `DECISIONS.md` — why we chose what we chose (append-only log)
- `CONSTRAINTS.md` — hard limits (security, scope, what's explicitly out)
- `ASSUMPTIONS.md` — things we believe but haven't verified
- `OPEN_QUESTIONS.md` — unresolved stuff, revisit before each phase
- `PROJECT_ROADMAP.md` — what phase we're in
- `configs/` — per-deployment-target configuration (first: wisconsin_union)
- `modules/` — actual code, filled in as built

First deployment target: Wisconsin Union Hotel & Club Suite, Madison, WI.
