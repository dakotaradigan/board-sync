---
name: bug-capture
description: Turn an error, stack trace, failing test, or CI failure into a bug card on the Linear or Jira board, with steps to reproduce, expected and actual results, and the likely file. Asks before creating and checks for an existing bug first. Use on /bug-capture, "file a bug for this", or when a test or command fails and the user doesn't want to fix it now.
---

# Bug capture

Before you start, read `../board-sync/SKILL.md` for the config and the shared rules. Make every board call through the tracker file it names (`../board-sync/trackers/<tracker>.md`). If `.board-sync.yml` is missing, run setup from `../board-sync/setup.md` first.

## 1. Gather the facts

From the error the user pasted, the failing test, or the CI log:
- **What failed**: the error type and message, first line only in the title.
- **Where**: the top frame in this repo's code (skip library frames): `file:line` and the function.
- **How to reproduce**: the exact command or test (`pytest tests/test_rank.py::test_ties`), or the user steps. Run it once if it's quick and safe, to confirm it fails and to record the real output.
- **Expected vs actual**: one line each.
- **No error message?** Some bugs are silent: a test CI never runs, a check that never fires. Then the repro is the command that shows the gap (for example, CI's test command, and the count of tests it finds against the count in the repo).
- **Context**: branch, commit (`git rev-parse --short HEAD`), and the CI run link if there is one.

Strip secrets, tokens, emails, and customer data from logs before they go on a card.

## 2. Check for an existing bug

**Find** with the error message and the function name. A match → "Looks like DAK-18. Add this as a comment?"

## 3. Ask

> File a bug? **<verb-first title>** · Area: <area> · Repro: `<command>`  (yes / edit / no)

Title example: "Fix crash when ranking two items with the same date".

## 4. Create

**Create bug** (tracker file) with the Area, in the backlog, and this description:

> **What happens:** <actual>
> **Expected:** <expected>
> **Steps to reproduce:**
> 1. <command or steps>
> **Where:** `file:line` in `function`
> **Error:** <the key 3–10 lines of the trace, in a code block>
> **Seen on:** branch, commit, CI link
> **Done when:** the repro command passes, and a test covers it.

Reply with the ID and link. If the user then wants it fixed, use the branch rule and run `done-check` before the PR.
