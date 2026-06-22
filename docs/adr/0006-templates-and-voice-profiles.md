# Tiered templates and named voice profiles

Two orthogonal, explicit constraints shape the writing, both chosen at invoke time:
**tiered templates** control length (Quick Note = 1–2 beats, Standard = 3, Proposal =
4–5) and **named voice profiles** control tone/register/sign-off (e.g. Warm Personal,
Friendly Business, Formal Business). We chose named presets over free-form tone
parameters or a single adaptive voice because presets are predictable, fast to pick,
and keep the personal/business register distinction explicit — which matters since
the tool serves both.

## Consequences

- Length and tone are independent: any template can pair with any voice profile.
- The skill accepts a **brief** in any form (bullets+goal, a draft to transform, or
  interview answers) and produces 2–3 subject-line options, the beats, and a
  voice-matched sign-off.
- Per-profile signature/contact blocks live in private config
  (see [ADR-0004](0004-local-library-and-config.md)).
