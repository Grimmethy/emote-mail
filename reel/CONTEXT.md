# CONTEXT — reel domain language

This file is the source of truth for the `reel` subproject's vocabulary,
same role as emote-mail's [`CONTEXT.md`](../CONTEXT.md) plays for that
project. Every doc, prompt, config key, and identifier here should use
these terms exactly.

## The core idea

`reel` turns a personal notes vault into a daily, mostly-automated Instagram
Reel: each morning it proposes a short list of **idea candidates** drawn
from recent notes, you **approve** one, and the pipeline renders it as a
narrated video of your **caricature** and publishes it.

## Glossary

- **Vault** — the author's local markdown notes/journals. Source material
  for ideas. Lives in its own **private vault repo** so a cloud scheduler
  can read it without the author's notes ever touching a public repo.

- **Vault repo** — a private GitHub repository holding a synced copy of the
  vault. The only bridge between "notes live on my machine" and "GitHub
  Actions needs to read them." The author is responsible for keeping it
  up to date; the pipeline only reads it.

- **Idea candidate** — one proposed video topic: a title, a one-line hook,
  a reference to the source note, and a **draft script** (~30-45s of
  spoken narration). Generated in batches of 3-5 per day.

- **Idea issue** — the daily GitHub issue (`Reel ideas — <date>`, labeled
  `reel-pending`) listing that day's idea candidates for review. The
  **approval surface** — the one place a decision gets made each day.

- **Approval** — the author commenting `/approve N` on the idea issue,
  naming which candidate becomes today's video. Authorization is checked
  (comment author must be the repo owner) before anything downstream runs.

- **Caricature** — the recurring black-and-white illustrated likeness of
  the author, the video equivalent of emote-mail's **avatar**. Same
  consistency-anchor idea: one written character-sheet description, one
  canon reference image, reused every time.

- **Canon caricature image** — the single static image of the caricature
  used as the animation source. Unlike emote-mail's ~24-emote library,
  `reel` needs exactly one strong reference image (D-ID animates it live
  per script; it does not need a pre-made image per pose).

- **Talk** — D-ID's unit of generation: one caricature image + one script
  + one voice in, one narrated mp4 out. Borrowed term, kept because it's
  the literal API/domain object we call.

- **Render** — the act of turning an approved idea's script into a video
  via the configured **video-gen provider** (D-ID in v1). A named seam:
  swapping providers means replacing the render step, not the pipeline.

- **Publish** — posting the rendered video to Instagram as a Reel via the
  Graph API's Content Publishing flow (create a media container, poll it,
  then publish it).

- **Pipeline** — the full chain: vault → idea candidates → idea issue →
  approval → render → publish → result comment.

- **Author** — the person approving ideas and appearing as the caricature.
  Same role as emote-mail's author, different medium.

## Seams (where behavior can change without redesigning the pipeline)

- **Idea-sourcing seam** — how vault content becomes idea candidates
  (currently: recency + tag scan, handed to Claude). Could change to a
  different notes source or ranking method without touching approval,
  render, or publish.
- **Render seam** — the video-gen provider (D-ID in v1). A real Live2D rig,
  HeyGen, or Runway could replace it as long as it still takes (canon
  image or model, script) and returns a video URL.
- **Publish seam** — Instagram Graph API today. A different channel
  (YouTube Shorts, TikTok) would be a new adapter at this seam, not a
  pipeline rewrite.

## Non-goals (v1)

- No real-time/interactive VTuber rig — the output is a pre-rendered
  narrated video, not a live stream.
- No automatic vault sync — the author pushes notes to the vault repo
  themselves.
- No unattended posting without human approval — the daily human step
  (picking an idea) is a deliberate design choice, not a gap to close.
- No Meta/Instagram account provisioning automation.
