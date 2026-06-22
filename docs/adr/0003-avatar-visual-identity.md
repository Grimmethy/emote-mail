# Avatar visual identity: stylized author, minimal line art, square white bg

Every emote depicts a single recurring **avatar** — a stylized, recognizable version
of the **author** — drawn in **minimal line art**, **square**, on a **white
background**, with consistent framing. A single recurring character (over varied
scenes or per-email generated art) is what makes a sequence of images read as one
*storybook*. The look is fixed in a **character sheet** baked into every image prompt
so all ~24 emotes stay on-model.

## Considered options

- **Subject:** recurring character chosen over varied scenes (cohesion) and over a
  fresh-per-email illustration (the author generates a reusable library once).
- **Style:** minimal line art chosen over flat vector, watercolor, and 3D — lightest
  files, easiest to keep consistent across many images, professional enough for
  business email. Trade-off: line art is the least emotionally expressive style, so
  selection leans on a larger tag vocabulary and expressive linework.
- **Specs:** square + white background chosen for simple, consistent generation and
  layout. Trade-off: white edges would look like boxes on dark backgrounds —
  mitigated by locking the email background light and seating each emote on a white
  card (see [ADR-0001](0001-storybook-email-as-output.md)).

## Consequences

- Changing the avatar's look means regenerating the library — deliberately a
  high-friction, rare event.
- The repo ships a **placeholder** character sheet; the author's real one is private
  config (see [ADR-0004](0004-local-library-and-config.md)).
