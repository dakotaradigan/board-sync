---
name: board-sync
description: Core of the board-sync pack. Sets up a Linear or Jira board for this repo, checks the setup still works (doctor), gives a five-line status, keeps the roadmap page, and holds the shared config, rules, and tracker calls that the other board-sync skills use. Use on /board-sync, "set up my board", "is my board connected?", "where am I?", or when another board-sync skill finds no .board-sync.yml.
metadata:
  version: 0.3.0
---

# Board sync (core)

This skill is the base of the pack. The other skills (`idea`, `spec-to-cards`, `done-check`, `standup`, `release-notes`, `clean`, `bug-capture`) read this file first for the config and the shared rules.

## Config

Read `.board-sync.yml` at the repo root (template: `config.example.yml` next to this file).

- Missing, or the tracker isn't connected, or the user types `/board-sync setup`: follow `setup.md`.
- Then read the tracker file that matches `tracker:`: `trackers/linear.md` or `trackers/jira.md`. That file says which tool to call for each named step (**Find**, **Create**, **Get card**, and so on). The skills say *what* to do; the tracker file says *how*.

Other skills find these files at `../board-sync/` from their own folder.

## Shared rules (every board-sync skill)

1. **Ask first.** Never create, edit, link, move, close, or cancel a card without a yes. Ask once per batch, as a numbered list. Accept "all", "none", or numbers.
2. **Search before you create.** Run the tracker file's **Find** step. A match → offer a comment on that card instead.
3. **One Area per card**, from `areas`. If none fits, say so and suggest one.
4. **Card format.** Title: short, verb first. Description: one or two plain sentences, then
   - `Done when:` one line, or a short checklist of acceptance criteria,
   - `Source:` the file, doc, PR, or error it came from.
   Other skills read the `Done when` part, so always write it.
5. **Card IDs in git.** Work on a card goes on a branch with its ID (`dak-31-short-title`, `ABC-31-short-title`). The PR title has the ID. The PR body has the tracker file's **Link keyword** line. The tracker's GitHub integration then moves the card. Don't move cards by hand when that integration is on.
6. **Fail small.** If a tracker call fails, say so in one line and carry on with the user's work. Never fake cards in a local file. If the tools are missing, go to `setup.md` step 2.
7. **Plain, short English** in every card, comment, and report.

## /board-sync doctor

Run on `/board-sync doctor`, "is my board still connected?", or when a skill sees a call fail twice. Follow `setup.md` > **Doctor**. It checks each link in the chain and reports one line per check.

## /board-sync status ("where am I?")

Read the roadmap page and the board, and answer in five lines or fewer:
- **Now:** the cards in the Now bucket and their status.
- **Just shipped:** cards finished in the last 7 days.
- **Blocked:** cards marked blocked (tracker file's **In progress and blocked**).
- **Ideas waiting:** count of open cards with `idea_label`.
- **Drift:** one line from `clean`'s drift check, if it finds any.

## Roadmap memory

The board shows *where things are*. The roadmap page remembers *why and in what order*.

- Buckets: **Now**, **Next**, **Later** (tracker file's **Buckets**). New idea cards go to Later unless the user says otherwise.
- One roadmap page (`roadmap_doc`; tracker file's **Roadmap page**). It lists each bucket's cards with one line of why, a **Shipped recently** list, and a **Decisions** list with dates.
- After a card is created, finished, dropped, or moves bucket, or the user makes a product decision, ask in one line: "Update the roadmap?" Edit only the part that changed, so the user's own edits stay.

## Start work on a card

When the user asks you to build a tracked card:
1. **Get card** (tracker file) and read its `Done when`.
2. Use the branch name from rule 5.
3. Keep the `Done when` in view while you work. Before the PR, run `done-check`.
