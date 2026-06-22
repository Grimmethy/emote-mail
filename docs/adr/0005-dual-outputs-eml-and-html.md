# Dual outputs: embedded `.eml` and standalone `.html`

The assembly script emits **two** artifacts per email: an **`.eml`** with the chosen
emotes embedded as **CID parts**, and a standalone **`.html`** preview. Because the
emote library is local (see [ADR-0004](0004-local-library-and-config.md)), images
can't be served from a URL — they must travel *inside* the message. The `.eml`/CID
path is the reliable way to do that: double-clicking opens a pre-filled draft in a
desktop mail client with images intact. The `.html` covers quick review and pasting
into webmail.

## Considered options

- CDN/`raw.githubusercontent`/GitHub Pages hosting — rejected because it would
  require committing the personal images, contradicting ADR-0004.
- Base64-in-HTML only — kept as the `.html` path but not relied upon, because
  webmail composers (notably Gmail) strip or re-handle embedded images on paste.

## Consequences

- The `.eml` path assumes a desktop mail client (Outlook / Apple Mail /
  Thunderbird). Only 3–5 small line-art emotes are embedded per email, so message
  size stays modest.
- The `.html` path carries a documented caveat about webmail stripping embedded
  images.
