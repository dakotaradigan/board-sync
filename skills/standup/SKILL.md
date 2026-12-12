---
name: standup
description: Write a short standup from the Linear or Jira board plus git - what moved yesterday, what is in progress, and what is blocked. Read only. Use on /standup, "write my standup", "what did I do yesterday?", or "what's in flight?".
---

# Standup

Before you start, read `../board-sync/SKILL.md` for the config and the shared rules. Make every board call through the tracker file it names (`../board-sync/trackers/<tracker>.md`). If `.board-sync.yml` is missing, run setup from `../board-sync/setup.md` first.

Read only: this skill changes nothing on the board.

## 1. Pick the window

Default: since the start of the last working day (on Monday, since Friday). The user can say "since Tuesday" or "this week".

## 2. Collect

- **Moved**: **Recent moves** (tracker file) for the window. Keep cards that changed status.
- **In progress** and **blocked**: **In progress and blocked**.
- **Git**: `git log --since="<window start>" --author="<git user.email>" --oneline --all` and merged PRs, if a GitHub tool is available. Match card IDs in branch names and messages to cards.
- **Untracked work**: commits or PRs with no card ID. List them so the user can add a card.

## 3. Write it

Keep it under 10 lines, ready to paste into Slack:

> **Yesterday**
> - Shipped DAK-41 Rank by recency (PR #182)
> - Moved DAK-44 to In Review
> **Today**
> - DAK-45 Search empty state (In Progress)
> **Blocked**
> - DAK-38 waiting on API key (blocked 3 days)
> _Untracked: 2 commits on fix/typo_

Group by person only if the user asks for the team. If nothing moved, say so in one line.

Then, once, offer anything the report suggests (ask first): a card for untracked work, or a move for a card whose PR merged but stayed open.
