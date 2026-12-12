---
name: spec-to-cards
description: Turn a PRD, spec, design doc, or the repo's roadmap and TODO docs into an epic and cards on the Linear or Jira board, each with acceptance criteria. Asks before creating anything and skips work already on the board or already shipped. Use on /spec-to-cards, "break this spec into tickets", "turn this PRD into cards", "import my roadmap", or after setup finds planning docs.
---

# Spec to cards

Before you start, read `../board-sync/SKILL.md` for the config and the shared rules. Make every board call through the tracker file it names (`../board-sync/trackers/<tracker>.md`). If `.board-sync.yml` is missing, run setup from `../board-sync/setup.md` first.

## 1. Pick the source

- The user gave a doc (a path, a pasted spec, or a link you can read): use it.
- No doc given: run **Find planning docs** below and ask which ones to use.

### Find planning docs

Search the repo (skip `node_modules`, `vendor`, `.git`, build output, and third-party or example folders):
- By name: `ROADMAP*`, `TODO*`, `PLAN*`, `BACKLOG*`, `PRD*`, `SPEC*`, `IDEAS*`, `CHANGELOG*` (only an "Unreleased" section), `docs/**/plan*`, `docs/**/roadmap*`, `docs/**/spec*`, `docs/adr/**`, `*.plan.md`.
- By heading in any Markdown file: "Next steps", "Roadmap", "TODO", "Future work", "Backlog", "Requirements", "User stories", "Open questions", "Known issues".
- Unchecked task lists (`- [ ]`). Skip checklists in reference or how-to docs (framework guides, templates); they describe a method, not open work.
- Code comments `TODO`, `FIXME`, `HACK`: list them as one group; most are too small for a card.

Show what you found before you read deeply:
> I found 3 planning docs: docs/PRD-search.md (a spec), evals/PLAN.md (5 next steps), and 14 TODO comments. Which ones?

## 2. Draft

**A spec or PRD** (one feature): draft one **epic** and 3–10 cards under it.
- Epic title = the feature. Epic description = the problem, the goal, and a link to the spec.
- One card per piece a person can finish and ship in a few days. Split by user-visible slice, not by layer ("Search returns results for exact names", not "Backend for search").
- Each card gets `Done when:` as 2–5 checkable acceptance criteria, written so `done-check` can test them against a diff ("Empty query shows the 5 most recent items"). Copy criteria from the spec when it has them; don't invent product decisions. If the spec leaves a choice open, add it as an "Open question" line on the card instead of picking.
- One Area per card. Order cards so the first one can ship alone.

**A roadmap, plan, or TODO doc** (many unrelated items): one card per open item, no epic, unless several items clearly belong to one feature.

For every draft:
- **Skip** items marked done or struck through, and items already shipped. Check `git log` for a matching commit or PR, and look in the code for the thing the item asks for.
- **Find** (duplicates). Mark matches "already tracked as ID".
- If the doc is old or the item may already be done, say "status unclear".
- `Source:` = the doc path and heading.

## 3. Ask once

> From docs/PRD-search.md: 1 epic and 5 cards.
> **Epic: Search the resume** (Chat)
> 1. Return results for exact names · Done when: 3 criteria
> 2. Rank by recency · Done when: 2 criteria
> ...
> Already tracked: DAK-23. Skipped as shipped: 1.
> Create all, pick numbers ("1, 2, 5"), show details, or none?

"Show details" prints each card's full criteria. Create only what the user picks.

## 4. Create

1. **Create epic**, then **Create child** for each card under it (tracker file). Without an epic, use **Create**.
2. Leave `idea_label` off: this is planned work, not a loose idea.
3. Reply with the epic link and the card IDs in one short list.

## 5. Leave a trail

Offer (ask first) to write the card IDs back into the source doc, next to each item, for example `- Rank by recency (DAK-41)`. The doc and the board then point to each other, and the next run skips them.
