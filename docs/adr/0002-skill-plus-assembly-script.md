# A Claude Code skill plus a Python assembly script

emote-mail is a **Claude Code skill** for the human-judgment work (writing beats
under constraints, selecting an emote per beat) **plus a small Python assembly
script** for the mechanical work a prompt cannot reliably do: reading local image
files, base64-encoding binary data, and constructing a valid multipart `.eml`. We
chose this over a pure prompt pack (can't encode images or build `.eml`), a
full CLI tool, and a hosted web app (both more infrastructure than warranted).

## Consequences

- The skill (`SKILL.md`) owns the brief → write → pick-tags flow, then invokes the
  assembly script with the beats and chosen tags.
- The script uses the Python **standard library `email`** module — zero
  dependencies, `.eml`/CID support built in.
- No server, no API keys, no send infrastructure; everything runs locally.
