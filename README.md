# emote-mail

Turn a short brief into a **storybook email** — a message laid out as a vertical
sequence of **beats**, each pairing one paragraph with one hand-drawn line-art
**emote** of a recurring **avatar**. The prose is written by AI under explicit
constraints; the images are yours.

> **Status:** design-defined, not yet built. This repo currently holds the project
> definition (this README, [`CONTEXT.md`](CONTEXT.md), and the
> [decision records](docs/adr/)). See [Roadmap](#roadmap).

---

## What it is

emote-mail is a **Claude Code skill** plus a small **assembly script**. You give it a
brief — bullet points, a rough draft, or answers to a short interview — and it:

1. **Writes** the email as a sequence of beats, in a tone you choose.
2. **Selects** an emote for each beat from your local library, by intent.
3. **Assembles** two output files: a ready-to-send `.eml` and an `.html` preview.

It is deliberately small and local: no server, no send infrastructure, no API keys.
You always review and send the result yourself.

## What it is *not*

- Not a newsletter or marketing-template tool.
- Not an email *sender* — it produces a draft; you send it.
- Not a host for your personal images. **Your emote library and personal details
  never get committed.** People who clone this repo get the *prompts* to make their
  own avatar, not your pictures.

## How a storybook email is built

```
 brief ──▶ [ AI: write beats ] ──▶ [ AI: pick emote tag per beat ]
                                              │
                          beats + tags        ▼
                                   [ assembly script (Python) ]
                                              │
                              ┌───────────────┴───────────────┐
                              ▼                               ▼
                         message.eml                     preview.html
                    (emotes embedded as            (standalone preview /
                     CID parts; opens as a          webmail paste, with
                     desktop draft to send)         strip caveat noted)
```

Each **beat** is one paragraph + one emote in one row. On wide screens the
text/image sides **alternate** beat to beat; on narrow screens each beat stacks
**image over text**. The email background stays light and every emote sits on a
white card, so the square white-background images never show hard edges — even in
dark-mode clients.

## Concepts

The full vocabulary lives in [`CONTEXT.md`](CONTEXT.md). The essentials:

| Term | Meaning |
|------|---------|
| **Beat** | One paragraph + one emote, one row. The unit of a storybook email. |
| **Avatar** | The recurring minimal-line-art character (a stylized you). |
| **Character sheet** | Fixed description of the avatar, baked into every image prompt — the consistency anchor. |
| **Emote** | One image of the avatar in one state, named by a **tag**. |
| **Tag** | Stable id + filename for an emote (`greeting`, `thinking`, …). |
| **Emote library** | Your ~24 local emotes. Lives on disk, never in the repo. 3–5 used per email. |
| **Image prompt** | Repo-shipped prompt to generate one emote (character sheet + per-emote variation). |
| **Template** | Length contract: Quick Note (1–2), Standard (3), Proposal (4–5) beats. |
| **Voice profile** | Named tone/sign-off constraints (Warm Personal, Friendly Business, …). |
| **Brief** | Your input: bullets+goal, a draft, or interview answers. |
| **Assembly script** | Python helper: (beats + tags) → `.eml` + `.html`. |

## The emote library (you generate the images)

This repo ships **image prompts**, not images. Each prompt is the shared
**character-sheet** block plus a per-emote variation, so every emote depicts the
same avatar. You run them through an image generator once, drop the results into a
local folder named by tag (`greeting.png`, `thinking.png`, …), and the skill picks
from them.

- **Style:** minimal line art, square, white background, consistent framing.
- **Size:** ~24 emotes at v1; only 3–5 appear in any email.
- **Privacy:** the prompts are public and swappable (drop in your own character
  sheet); your generated images stay local.

## Configuration

Personal details live in **private config** that is gitignored. The repo ships
`*.example` files showing the shape:

- your real **character sheet** (used when you regenerate emotes),
- per-**voice-profile** signature/contact blocks,
- the path to your local **emote library** folder.

> ⚠️ Private config lives inside the repo folder but is **gitignored**. Keep your
> real files named per the gitignore patterns so they never get committed.

## Usage (planned)

```
# inside Claude Code, in this repo
/emote-mail

# you supply: a brief, a Template, and a Voice profile
# you get back: subject options + the storybook beats, plus message.eml and preview.html
```

You'll be asked (or can supply up front): the **brief**, which **template**, and
which **voice profile**. The skill returns 2–3 subject-line options, the written
beats, a voice-matched sign-off, and the two output files.

## Project layout (planned)

```
emote-mail/
├── README.md                 # this file
├── CONTEXT.md                # domain language (source of truth)
├── LICENSE                   # MIT
├── .gitignore                # excludes private config + any local images
├── docs/adr/                 # architecture decision records
├── SKILL.md                  # the Claude Code skill definition
├── prompts/
│   ├── character-sheet.example.md   # swappable avatar description
│   └── emote-prompts.md             # ~24 image prompts (one per tag)
├── voices/                   # voice profile constraint blocks
├── templates/                # Quick Note / Standard / Proposal contracts
├── config/
│   └── *.example             # shape of private config
└── assemble/                 # Python assembly script (stdlib email)
```

## Design decisions

Every load-bearing choice is recorded as an ADR in [`docs/adr/`](docs/adr/), so the
reasoning survives and future changes argue with the record rather than guessing.
Start with [ADR-0001](docs/adr/0001-storybook-email-as-output.md).

## Roadmap

1. **Repo setup** — license, `.gitignore`, skeleton. *(next)*
2. **Image prompts** — ~24 emote prompts + swappable character sheet.
3. **Constraints & voice** — templates, voice profiles, emote-tag taxonomy, config examples.
4. **Assembly script** — Python: tags → base64 → `.eml` + `.html`.
5. **Skill wiring** — `SKILL.md` tying brief → write → pick emotes → assemble.
6. **End-to-end test** — sample email with placeholder emotes; verify both outputs.

## License

MIT (planned). The license governs the skill and the prompt framework. Your personal
images and config are never part of the repo.
