# AGENTS.md — sedb-reloaded-again

Fork of the upstream **SEDB-RELOADED** Space Engineers Discord bridge Torch plugin. This fork fixes a specific bug: when the SE dedicated server pauses (e.g. no players), the plugin's heartbeat dies and the Discord bridge stops working until restart. Fix: add a watchdog that detects heartbeat death + restarts it.

## What this is

Fork of the upstream **SEDB-RELOADED** Space Engineers Discord bridge Torch plugin. This fork fixes a specific bug: when the SE dedicated server pauses (e.g. no players), the plugin's heartbeat dies and the Discord bridge stops working until restart. Fix: add a watchdog that detects heartbeat death + restarts it.

## Where work lives (RULE — non-negotiable)

**Every task on this repo is a ticket on the [Personal Projects board](https://github.com/users/Godimas101/projects/2).** YOU (the agent) create the ticket BEFORE touching anything. No exceptions for "small" work.

Concrete rules — same as everywhere:

- **Starting work?** Open a ticket, add to the board, set Status = **In Progress**, then start.
- **Have an idea for later?** Ticket in **Backlog**. Not in memory, not in a README, not in NOTES.md.
- **Need Chris to check something before closing?** Move to **In QA** and comment what he needs to look at. Do NOT set to Done — that's Chris's call after review.
- **Finished + verified yourself?** Close the ticket with a closing summary (what you did / problems + solutions / anything NOT done).
- **Same-session micro-work?** Open + close in the same session — but the ticket exists.
- **Older than 30 days in Done?** The weekly cron moves it to Archived. The closed ticket persists.

Ticket body shape: see memory `[[feedback-ticket-body-shape]]` — What/Why → Acceptance → Related → Notes. Priority defaults to P2, Kind defaults to Feature.

## How to verify (before flagging In QA or closing)

- Build the plugin (`.dll`), install into a Torch dedicated server, pause the server (all players disconnect), wait ~5 minutes, and verify Discord bridge still works when a player rejoins.
- Test the reverse: normal player activity, no false-positive watchdog restarts.
- If touching the C# code: watch for null-ref crashes on server startup — Torch's lifecycle is fragile.

## MUST NOT

- Rewrite the Discord bridge core — this fork's SCOPE is the pause-death fix only. Broader changes belong upstream, not here.
- Break compatibility with the upstream config format — users bringing configs from the upstream mod should Just Work.
- Remove the upstream author's LICENSE / attribution.

## Related

- Upstream: SEDB-RELOADED (linked from README)
- Memory: `[[project-sedb-fork]]` — full context on the pause-death bug and the watchdog approach

---

*Part of Chris's `Godimas101` personal repos. Companion guide: [`personal-projects/docs/git-infrastructure.md`](https://github.com/Godimas101/personal-projects/blob/main/docs/git-infrastructure.md) covers the full infrastructure.*