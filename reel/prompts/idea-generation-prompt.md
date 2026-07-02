# Idea-generation prompt (template)

The prompt `generate_ideas.py` will send to Claude, once built, to turn a
vault digest into idea candidates. Kept here as a reviewable, editable
artifact separate from the (not yet written) script that sends it.

## Inputs the script assembles before sending

- `{{VAULT_DIGEST}}` — excerpts from notes touched in the last
  `vaultLookbackDays` (see `config/config.example.json`), or explicitly
  tagged `#video-idea`. Recent-first, trimmed to a token budget.
- `{{CANDIDATE_COUNT}}` — how many ideas to propose (default 4).
- `{{RECENT_TITLES}}` — titles of ideas proposed in the last N days, so the
  model avoids repeating a topic that was already suggested (approved or
  not).

## Prompt body

> You are helping turn personal journal/notes excerpts into short-form
> video ideas for a daily Instagram Reel. The speaker appears as an
> animated black-and-white caricature narrating directly to camera for
> about 30-45 seconds per video.
>
> Notes excerpts (most recent first):
> {{VAULT_DIGEST}}
>
> Ideas already proposed recently (do not repeat these topics):
> {{RECENT_TITLES}}
>
> Propose {{CANDIDATE_COUNT}} distinct video ideas grounded in the notes
> above. For each, give:
> - `title`: a short working title (not the video's spoken hook)
> - `hook`: the first line the caricature would say, written to stop a
>   scroll in the first 2 seconds
> - `source_note`: which excerpt it's drawn from, in a few words
> - `script`: the full ~30-45 second narration, written in first person, in
>   a plain-spoken conversational register — no stage directions, just what
>   gets said aloud
>
> Favor ideas with a clear single point, a personal or specific detail from
> the notes (not generic advice), and a natural spoken close. Avoid ideas
> that need visuals, text overlays, or cuts to work — the only visual is the
> caricature talking.
>
> Return the candidates as a JSON array of objects with exactly those four
> keys, ranked best-first.

## Notes for whoever wires this up

- Keep the JSON-array-of-four-keys contract exact — `parse_approval.py` and
  the issue-formatting step will depend on it.
- If candidates keep reading as generic rather than notes-grounded, tighten
  `{{VAULT_DIGEST}}` selection (e.g. require a direct quote) before changing
  this prompt.
