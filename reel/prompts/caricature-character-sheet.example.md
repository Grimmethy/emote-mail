# Caricature character sheet (example / template)

Public, swappable template — parallels emote-mail's
[`character-sheet.example.md`](../../prompts/character-sheet.example.md).
Copy this to `caricature-character-sheet.local.md` (gitignored) and fill in
your real description. This block is the consistency anchor for the single
**canon caricature image** that D-ID animates every day — unlike emote-mail's
~24-emote library, `reel` only ever needs this one strong reference image.

## Fixed style (do not vary)

- Medium: **black-and-white caricature**, exaggerated but recognizable
  proportions (the point of a caricature — pick 2-3 features to exaggerate,
  not everything).
- Composition: head-and-shoulders or waist-up, facing camera or a slight
  three-quarter angle — D-ID needs a clear, forward-facing face to animate
  lip movement convincingly. Avoid extreme profile angles.
- Background: plain, uncluttered (D-ID crops/frames around the face; a busy
  background risks distracting from the talking-portrait effect).

## Caricature description (fill in your own)

- Build / body type: <describe>
- Hair: <style, length>
- Face: <the 2-3 features exaggerated for caricature effect — e.g. glasses,
  jawline, eyebrows>
- Signature item: <the recognizable constant, if any>
- Expression (default/neutral): <the resting expression D-ID's animation
  will play off of>
- Notes: <anything that must stay identical if you ever regenerate this
  image>

## Generating the canon image

1. Fill in the description above.
2. Feed it to an image generator with the fixed style block. Generate a few
   variations and pick the one that reads clearly as *you*, in caricature,
   facing forward.
3. Host that single image somewhere D-ID can fetch by URL (see
   `reel/README.md` one-time setup) and record the URL as the
   `AVATAR_SOURCE_URL` secret.
4. Treat it as canon: don't regenerate it casually, since every rendered
   video depends on it looking like the same "person" every day (same
   principle as emote-mail's avatar consistency, see
   [ADR-0003](../../docs/adr/0003-avatar-visual-identity.md) in emote-mail).
