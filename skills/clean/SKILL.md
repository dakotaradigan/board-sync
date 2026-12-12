---
name: clean
description: Groom the Linear or Jira board. Flags stale cards, likely duplicates, cards with no Area, and drift between merged code and open cards, then asks before it fixes anything. Use on /clean, "groom the board", "is my board up to date?", "clean up the backlog", or /board-sync check.
---

# Clean

Before you start, read `../board-sync/SKILL.md` for the config and the shared rules. Make every board call through the tracker file it names (`../board-sync/trackers/<tracker>.md`). If `.board-sync.yml` is missing, run setup from `../board-sync/setup.md` first.

## 1. Scan (read only)

Run these and collect the results. Use the tracker file's step for each.
1. **Stale**: In Progress cards with no update in 14 days, and backlog cards with no update in 90 days.
2. **Duplicates**: open cards whose titles share most key words, or that `Source:` the same doc line. Compare within an Area first.
3. **No Area**: open cards with none of the `areas` labels (or components), or with two.
4. **Drift**: merged work whose card is still open. Read `git log --merges --since="14 days ago" --oneline` on the default branch (or merged PRs), find card IDs in branch names and titles, and check each card's status.
5. **No criteria**: open cards in Now or In Progress with no `Done when` line.

## 2. Report

One short list per check, top 10 each, oldest first, with one suggested fix per card:

> **Stale (3)**
> 1. DAK-20 Fix function routing · In Progress since Mar 21 → move back to Backlog?
> **Duplicates (1)**
> 2. DAK-33 and DAK-36 "Cache fit results" → merge 36 into 33?
> **No Area (2)**
> 3. DAK-35 Add dark mode → Area: Site?
> **Drift (1)**
> 4. PR #180 merged, DAK-31 still In Progress → move to Done?

Nothing found for a check → one line "✅ none".

## 3. Fix on yes

Ask once: "Fix all, pick numbers, or none?" Then apply only those, using **Move**, **Promote / merge / cancel**, **Edit labels**, or **Comment**. For a stale card, offer a comment ("Still planned?") as the gentler fix. Never cancel a card in bulk without listing each one.
