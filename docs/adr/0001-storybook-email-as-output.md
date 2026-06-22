# Storybook email as inline HTML output

The output is an **inline HTML email** — the storybook *is* the message body, a
sequence of beats (paragraph + emote) the recipient sees directly in their inbox —
rather than a linked web page, a PDF attachment, or markdown the author assembles by
hand. This keeps the experience email-native (no click-out, no attachment to open)
at the cost of working within email HTML's constraints: table-based layout, light
background, and images delivered per [ADR-0005](0005-dual-outputs-eml-and-html.md).

## Consequences

- Layout is table-based and conservative; the email background is locked light so
  the square white-background emotes (see
  [ADR-0003](0003-avatar-visual-identity.md)) never show hard edges.
- Beats alternate text/image sides on wide screens and stack image-over-text on
  narrow screens.
