# Approval UX: daily GitHub issue, approve via comment

The author wants exactly one required human step per day: reviewing a short
list of idea candidates and picking one. That approval needs to both be
easy to do from anywhere (including a phone) and cleanly trigger the
render/publish half of the pipeline via a GitHub Actions event.

## Considered options

- **GitHub issue + `/approve N` comment** (chosen) — `generate_ideas.py`
  opens an issue with the day's candidates; the author comments a short
  command; an `issue_comment` webhook triggers the publish workflow. No new
  surface to build — GitHub's mobile app and email notifications already
  make this reachable anywhere, and the issue thread doubles as a log
  (candidates shown, choice recorded, result posted back).
- **Local CLI in Claude Code** — an interactive command the author runs each
  morning. Rejected because it reintroduces a manual "go start this"
  step and doesn't fire from a phone, working against "automate everything
  except the one decision."
- **Email or Slack approval** — would need its own inbound-parsing
  integration and credential; GitHub issues get the same effect for free
  since the pipeline already lives on GitHub.

## Consequences

- The publish workflow must **authorize** the comment (author must be the
  repo owner) before acting on it, since `issue_comment` fires for any
  commenter.
- The idea issue is also the pipeline's audit trail: candidates, the
  approval, and the eventual result (permalink or error) all land in one
  thread.
- Comment-command parsing (`/approve N`) is simple enough to unit-test with
  no network dependency once the pipeline is actually built.
