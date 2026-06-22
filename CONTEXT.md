# CONTEXT — emote-mail domain language

This file is the source of truth for the project's vocabulary. Every doc, prompt,
config key, code identifier, and commit message should use these terms exactly.
When a term sharpens or a new concept earns a name, update it here first.

## The core idea

emote-mail turns a short brief into a **storybook email**: an email laid out as a
vertical sequence of **beats**, where each beat pairs one paragraph of writing with
one line-art **emote** of the author's **avatar**. The writing is produced by AI
under explicit constraints; the images are drawn by the author from prompts this
project ships.

## Glossary

- **Storybook email** — the output artifact. An email whose body is a sequence of
  beats rendered as alternating text/image rows. Not a newsletter, not a template —
  a short illustrated message.

- **Beat** — one unit of a storybook email: exactly one paragraph paired with
  exactly one emote, occupying one row. The text/image sides alternate per beat
  (left/right) on wide screens; beats stack image-over-text on narrow screens.

- **Avatar** — the single recurring character depicted in every emote: a stylized,
  minimal-line-art version of the author. The avatar is the project's through-line;
  it is what makes a sequence of images feel like one storybook rather than clip art.

- **Character sheet** — the fixed, written description of the avatar's appearance
  (features, build, signature item, line-art style). It is the *consistency anchor*:
  the same character-sheet block is embedded in every image prompt so all emotes
  depict the same person. The author's real character sheet is **private config**;
  the repo ships a template version with placeholders.

- **Emote** — a single image of the avatar in one expressive/communicative state
  (e.g. greeting, thinking, reassuring). Square, white background, consistent
  framing. Identified by a **tag**.

- **Tag** — the stable identifier for an emote (e.g. `greeting`, `thinking`,
  `key-point`). Used as both the selection key (how a beat names the emote it wants)
  and the filename on disk (`greeting.png`). One tag = one emote = one filename.

- **Emote library** — the full local collection of emotes (~24 at v1). Lives on the
  author's drive, **never in the repo**, so the author's personal image set can't be
  reused by people who clone the project. Only 3–5 emotes appear in any one email.

- **Image prompt** — a text prompt the repo ships for generating one emote. Composed
  of the shared character-sheet block plus a per-emote variation (the pose/expression
  for that tag). The author runs these through an image generator to build their
  library. Prompts are public; the resulting images are not.

- **Template** — a named length contract for an email, chosen at invoke time:
  - **Quick Note** — 1–2 beats
  - **Standard** — 3 beats
  - **Proposal** — 4–5 beats

- **Voice profile** — a named constraint block governing tone, register, formality,
  emoji policy, and sign-off style (e.g. `Warm Personal`, `Friendly Business`,
  `Formal Business`). Chosen at invoke time. Signature/contact details per profile
  live in **private config**.

- **Brief** — the input the author hands the skill. May be bullet points + recipient
  + goal, a rough draft to transform, or answers to a guided interview. The skill
  accepts any of these.

- **Author** — the person writing the email (you). Distinct from the **recipient**.

- **Assembly script** — the Python helper (stdlib `email`, zero dependencies) that
  takes the written beats plus the chosen emote tags and produces the output
  artifacts. It owns the mechanical work AI prompts can't do: reading local image
  files, base64-encoding them, and constructing valid email/HTML.

- **Outputs / artifacts** — the two files the assembly script emits per email:
  - **`.eml`** — a complete message with emotes embedded as CID parts. Opens as a
    pre-filled draft in a desktop mail client; the reliable path for embedded images.
  - **`.html`** — a standalone preview for review or pasting into webmail (with the
    documented caveat that webmail composers may strip embedded images).

- **Private config** — gitignored, local-only configuration: the author's real
  character sheet, the per-profile signature/contact blocks, and the path to the
  emote library folder. The repo ships `*.example` counterparts only.

## Seams (where behaviour can change without editing in place)

- **Emote-selection seam** — the mapping from a beat's communicative intent to a
  tag. The library can grow or the selection logic can change behind this seam
  without touching writing or rendering.
- **Output-rendering seam** — the assembly script's interface: (beats + tags) in,
  (`.eml` + `.html`) out. New output formats are new adapters at this seam.

## Non-goals (v1)

- No sending infrastructure (no SMTP, no API send). The author reviews and sends.
- No hosted/server component. The skill runs locally inside Claude Code.
- No committing of personal images or personal config to the public repo.
