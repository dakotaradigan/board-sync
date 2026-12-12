---
name: done-check
description: Before a PR links to a card, check the diff against the card's "Done when" acceptance criteria, so a card only closes when the work is really done. Picks a closing link or a partial link, and spots other cards the PR also finishes. Use before opening or updating a PR, on /done-check, or when the user asks "is this card done?".
---

# Done check

Before you start, read `../board-sync/SKILL.md` for the config and the shared rules. Make every board call through the tracker file it names (`../board-sync/trackers/<tracker>.md`). If `.board-sync.yml` is missing, run setup from `../board-sync/setup.md` first.

Run before you open a PR (or when the user asks). The goal: the PR closes a card only when every criterion is met.

## 1. Find the cards

- The card in the branch name and PR title (rule 5).
- Other open cards in the same Area(s) as the changed files whose `Done when` the diff might meet (**Find** with key words from the diff).

## 2. Read the criteria

**Get card** for each and read `Done when`. If a card has no criteria, use its title and description, and say "no criteria on this card".

## 3. Check each criterion against the work

For each criterion, mark one:
- ✅ **met**, with evidence: the file and line, a test that covers it, or a command you ran and its output.
- ❌ **not met**: what is missing.
- ❓ **can't tell from code** (for example "looks right on mobile"): say what the user should check.

Use the diff against the base branch (`git diff <base>...HEAD`) and run the repo's tests for the touched area if they are quick. Don't mark ✅ on a guess.

## 4. Report and ask

> **DAK-41 Rank by recency**: 2 of 3 met.
> ✅ newest first by default (search.py:88, test_rank_recent)
> ✅ ties sorted by title (test_rank_ties)
> ❌ "Sort" menu has a Relevance option: not in this diff
> Link as: **partial** (card stays open) · finish it first · close it anyway?
> Also covers **DAK-44** (all 2 criteria met). Link it?

## 5. Write the PR text

- All met → the tracker file's **Link keyword** line (closes on merge).
- Some met → the **Partial link** line, and list the open criteria in the PR body.
- The user says close anyway → use **Link keyword**, and offer (ask first) a **Comment** on the card that lists what was left out.

Never change the card itself here. The tracker's GitHub integration does the move.
