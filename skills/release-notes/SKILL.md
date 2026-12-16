---
name: release-notes
description: Turn the cards finished since the last git tag (or a date) into plain-English release notes grouped by Area, cross-checked against merged PRs. Use on /release-notes, "write release notes", "what shipped since v1.2?", or before tagging a release.
---

# Release notes

Before you start, read `../board-sync/SKILL.md` for the config and the shared rules. Make every board call through the tracker file it names (`../board-sync/trackers/<tracker>.md`). If `.board-sync.yml` is missing, run setup from `../board-sync/setup.md` first.

## 1. Pick the range

- Default: since the last tag. `git describe --tags --abbrev=0` gives the tag; `git log -1 --format=%cI <tag>` gives its date.
- No tags: ask for a date, or use the last 14 days.
- The user can name a range ("since v1.2", "this month").

## 2. Collect

- **Done since** (tracker file) from the range start: finished cards with their Area, title, and description.
- Merged PRs in the range, with their titles: the GitHub tool, or `git log <tag>..HEAD --merges --oneline` (merge commits often show only the branch name, so prefer PR titles).
- Match cards to PRs two ways: card IDs in the PR's branch, title, or body, **and** the PR links on each card (**Get card**, `attachments`). Cards made after the work (backfilled) have the PR link but no ID in the branch.
- Cross-check:
  - a merged PR with no card → list under "Other changes" from its title,
  - a Done card with no PR in the range → leave it out, unless the user says it shipped (it may have been closed by hand or shipped earlier).

## 3. Write

Group by Area, in the order of `areas`. One line per change, written for users, not engineers: what they can now do, not how it was built. Drop internal-only cards (Tooling, refactors, tests) into a last "Under the hood" group, or leave them out if the user wants a public version.

> ## v1.3 (2026-12-12)
> ### Chat
> - Answers now stop when you press Stop. (DAK-27)
> ### Fit map
> - The heat map shows which resume parts back each grade. (DAK-28)
> ### Under the hood
> - Board sync installed. (DAK-31)

Show it first. Then offer (ask first) where to put it: `CHANGELOG.md` (a PR), a GitHub release draft, or the roadmap page's **Shipped recently**.
