# Emote library and personal config stay local; repo ships prompts only

The author's **emote library** (the generated avatar images) and **private config**
(real character sheet, per-profile signatures/contact, library path) are **never
committed**. The public repo ships only the **image prompts** and `*.example` config.
The reason is deliberate: the repo is public, and the author does not want others
reusing their personal image set — cloners get the prompts to generate *their own*
avatar, not the author's pictures.

## Considered options

- **Library location:** local folder outside version control, chosen over committing
  images (would publish the personal set) or base64-in-repo. The skill finds emotes
  by a **convention folder + tag filenames** (`greeting.png`, …) so a tag maps
  directly to a file.
- **Config location:** kept inside the repo folder but **gitignored**, chosen over a
  fully external `~/.emote-mail/` directory for convenience (everything in one
  place). Trade-off: a `.gitignore` slip could leak private data, so the ignore
  patterns are load-bearing and `*.example` files document the shape.

## Consequences

- The library being local forces the delivery mechanism: local files can't be
  URL-referenced in a sent email, so selected emotes are embedded
  (see [ADR-0005](0005-dual-outputs-eml-and-html.md)).
- `.gitignore` correctness is a safety property, not a convenience — test it before
  the first push.
