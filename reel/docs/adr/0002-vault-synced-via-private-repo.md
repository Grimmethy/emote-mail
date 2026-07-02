# Vault access: sync to a private GitHub repo

Idea generation needs to read the author's notes vault, but the vault is
local markdown on the author's machine and the daily generation step needs
to run unattended, on a schedule, in GitHub Actions — a cloud runner with no
access to that machine's disk.

## Considered options

- **Private GitHub repo** (chosen) — the author syncs (or already keeps) the
  vault as its own private git repo; the workflow checks it out each
  morning via a deploy key or fine-grained PAT. Fully cloud-based
  automation once set up; no extra service accounts beyond GitHub's own
  access control, which the author already trusts with this codebase.
- **Local generation, cloud everything else** — a local script/skill run by
  the author (or a local scheduled task) produces just the day's idea
  shortlist and pushes it to the issue; only approval-handling, render, and
  publish run in the cloud. Keeps the vault fully local, but reintroduces a
  daily manual step the author explicitly wants automated away, and adds a
  local-cron dependency to keep alive.
- **Google Drive sync** — mirror the vault into Drive, pull it via a service
  account. Workable, but adds a second cloud identity/credential to manage
  for no benefit over a repo the author already has git tooling for.

## Consequences

- The vault repo must stay **private** — it is the one place the author's
  raw notes exist outside their own machine, and privacy here matters as
  much as it does for emote-mail's local-only emote library and character
  sheet.
- A `VAULT_DEPLOY_KEY` (or PAT) becomes a required, sensitive secret on this
  repo; scope it read-only to the vault repo specifically.
- The author is responsible for pushing vault updates; the pipeline has no
  sync logic of its own (see non-goals in [`../../CONTEXT.md`](../../CONTEXT.md)).
