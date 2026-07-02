# Video-gen provider: D-ID Talks API for v1

The pipeline needs to turn (one canon caricature image, one script) into a
narrated video. No true Live2D/VTuber rig exists for the caricature, and
building/hosting one is a separate project on its own. D-ID's Talks API
animates a single static image with lip-synced narration from text, which
gets "animated caricature talking" without that build, at the cost of not
being a real interactive rig.

## Considered options

- **D-ID** (chosen) — takes one static image + a script, returns a
  lip-synced narrated mp4. Matches what we already have (one canon
  illustration, like emote-mail's canon emote) and needs no per-day asset
  prep. Result URLs are themselves publicly fetchable, which conveniently
  satisfies Instagram's `video_url` requirement with no extra hosting.
- **HeyGen** — stronger for photorealistic human avatars trained from video;
  less suited to a stylized line-art caricature and geared toward a
  different look than "animated caricature."
- **Runway** — general text/image-to-video, more flexible motion, but not
  built for talking-head narration with lip-sync, and less predictable for
  a consistent daily character across renders.
- **Build a real Live2D/VTube Studio rig** — the "correct" long-term answer
  for genuine VTuber-style animation, but a significant standalone project
  (rigging, a render/streaming pipeline) disproportionate to a v1.

## Consequences

- The v1 output is a talking portrait, not a live rig — stated explicitly
  as a non-goal so expectations stay calibrated.
- The **render seam** (canon image/model + script in, video URL out) is
  kept narrow specifically so a real rig, HeyGen, or Runway can replace D-ID
  later without touching idea generation, approval, or publishing.
- Requires a D-ID account/API key and picking one voice id once
  (`config.local.json`); no other per-run manual work.
