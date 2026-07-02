# reel — daily Instagram avatar video automation (design doc)

Turn your existing notes vault into a **daily video idea shortlist**, let you
approve one with a single comment, then automatically render it as a short
narrated video of your black-and-white caricature and publish it to
Instagram as a Reel.

> **Status:** design-defined, not yet built. This folder currently holds the
> project definition only — this README, [`CONTEXT.md`](CONTEXT.md), the
> [decision records](docs/adr/), and the prompt/config templates. No scripts
> or GitHub Actions workflows exist yet. Revisit this doc when you're ready
> to build; see [Build order](#build-order-when-youre-ready) at the bottom.

This is a **sibling project to [emote-mail](../README.md)**, not part of it:
emote-mail turns a brief into a storybook email; `reel` turns your notes into
a daily Instagram video. They share conventions (ADRs, gitignored private
config, a public character-sheet template, "your personal likeness/notes
never get committed") but are otherwise independent.

## Why it's built this way

You don't want to commit to making a video every day, but you do want the
*idea generation* and *publishing* automated, with **you** as the one
required human step: picking which idea gets made today. See
[`docs/adr/`](docs/adr/) for the reasoning behind each load-bearing choice
made below.

## Planned pipeline

```
private vault repo (your notes) ──▶ [ scheduled: generate_ideas.py ]
                                              │
                          Claude ranks 3-5 idea candidates + draft scripts
                                              ▼
                                   GitHub issue "Reel ideas — <date>"
                                              │
                          you comment  /approve N
                                              ▼
                          [ triggered: parse_approval.py ]
                                              │
                                              ▼
                          [ generate_video.py ]  ──▶  D-ID Talks API
                                   (canon caricature image + script → mp4)
                                              │
                                              ▼
                          [ post_instagram.py ]  ──▶  Instagram Graph API
                                   (Reels container → publish)
                                              │
                                              ▼
                          issue comment: posted permalink, or the error
```

Both scheduled steps are planned as GitHub Actions workflows:
`reel-daily-ideas.yml` (cron + manual dispatch, generates the idea issue)
and `reel-publish-on-approval.yml` (triggered by an `issue_comment`,
renders and posts).

## Key decisions already made (see ADRs for reasoning)

- **Vault access**: notes are local markdown. Since GitHub Actions can't
  read your disk, the plan is to sync the vault to its own **private**
  GitHub repo that the workflow checks out each morning.
  ([ADR-0002](docs/adr/0002-vault-synced-via-private-repo.md))
- **Approval UX**: a daily GitHub issue listing idea candidates; you approve
  by commenting `/approve N` on it.
  ([ADR-0003](docs/adr/0003-approval-via-github-issue-comment.md))
- **Video rendering**: **D-ID**'s Talks API — it animates one static image
  (your canon caricature, treated like emote-mail's canon emote) with
  lip-synced narration from a script. This is the closest practical match to
  "animated caricature talking" without building/hosting a real Live2D rig,
  and it's a deliberate v1 compromise — swapping in a real rig, HeyGen, or
  Runway later is a seam, not a rewrite.
  ([ADR-0001](docs/adr/0001-video-gen-provider-did.md))
- **Posting**: Instagram Graph API's Content Publishing flow (Reels).

## What this will *not* do, even once built

- **No real Live2D/VTuber rig.** A talking portrait, not an interactive
  rigged model.
- **No Meta/Instagram account provisioning.** Getting an Instagram Business
  account linked to a Facebook Page, and a Meta App with
  `instagram_content_publish` permission, is a manual one-time step you'll
  need to do yourself — no coding session can do this for you.
- **No vault-sync daemon.** You're responsible for pushing your notes to the
  private vault repo; the workflow only ever reads it.
- **No retries beyond one poll-with-timeout.** Failures get reported back on
  the issue for a manual re-run, not silently retried.

## One-time setup (once you decide to build this)

1. **Private vault repo** — your notes vault (or a copy) in its own private
   GitHub repo, with a deploy key or fine-grained PAT for read access.
2. **Canon caricature image** — fill in
   `prompts/caricature-character-sheet.local.md` (copy from the `.example`
   file, gitignored) with your real appearance, generate one canon
   black-and-white portrait from it, and host it somewhere D-ID can fetch by
   URL.
3. **D-ID account** — API key + a chosen voice id from `GET /voices`.
4. **Instagram Business/Creator account** linked to a Facebook Page, plus a
   **Meta App** with `instagram_content_publish` permission (add your own
   account as a tester if the app hasn't been through App Review). You'll
   need the IG user id and a long-lived access token.
5. **Anthropic API key** for idea generation.
6. All of the above become **GitHub Actions repository secrets**:
   `ANTHROPIC_API_KEY`, `VAULT_REPO`, `VAULT_DEPLOY_KEY`, `DID_API_KEY`,
   `AVATAR_SOURCE_URL`, `IG_USER_ID`, `IG_ACCESS_TOKEN`.
7. Copy `config/config.example.json` to `config/config.local.json`
   (gitignored) and fill in your vault lookback window, D-ID voice id, and
   caption/hashtag defaults.

## Planned layout

```
reel/
├── README.md                        # this file
├── CONTEXT.md                       # domain language
├── docs/adr/                        # architecture decision records
├── prompts/
│   ├── caricature-character-sheet.example.md   # public template
│   └── idea-generation-prompt.md               # prompt for turning notes into ideas
├── config/
│   └── config.example.json          # shape of private config
└── scripts/                         # not yet built
    ├── common.py                    # env/secret loading, GitHub REST helpers
    ├── generate_ideas.py            # vault scan -> Claude -> opens the daily issue
    ├── parse_approval.py            # reads issue_comment webhook -> approved idea
    ├── generate_video.py            # D-ID: create talk, poll, download mp4
    ├── post_instagram.py            # IG Graph API: create container, poll, publish
    └── tests/
```

Two more files land at the repo root when built (GitHub requires workflows
there): `.github/workflows/reel-daily-ideas.yml` and
`.github/workflows/reel-publish-on-approval.yml`.

## Build order (when you're ready)

1. `scripts/common.py` — secret/config loading, small GitHub REST helpers.
2. `scripts/generate_ideas.py` + `reel-daily-ideas.yml` — get the daily
   issue appearing reliably before touching video/posting.
3. `scripts/parse_approval.py` — comment-command parsing, unit-testable
   with no network calls.
4. `scripts/generate_video.py` — D-ID integration; verify manually with one
   hand-run script before wiring it into a workflow.
5. `scripts/post_instagram.py` — Instagram Graph API integration; same
   manual-first approach given how unforgiving that API is to debug blind.
6. `reel-publish-on-approval.yml` — wire the three together, add the
   success/failure issue-comment step.
