---
name: idea
description: Capture ideas as cards on the Linear or Jira board (after asking), and review open ideas. Use when the user voices an idea that is not the current task ("we should also", "later", "it would be nice if", /idea), or asks to see, triage, promote, merge, or drop ideas (/ideas).
---

# Idea

Before you start, read `../board-sync/SKILL.md` for the config and the shared rules. Make every board call through the tracker file it names (`../board-sync/trackers/<tracker>.md`). If `.board-sync.yml` is missing, run setup from `../board-sync/setup.md` first.

## Spot an idea

An idea is a change the user wants but isn't asking you to do now. Signs:
- "we should also...", "later...", "one day...", "note that...", "it would be nice if..."
- `/idea <text>`
- a follow-up you noticed while working, and the user agreed with it

Don't capture: the task you're doing now, questions, or things the user rejected.

## Ask, then create

1. Ask in one short message, then go back to the current task:
   > Add to <tracker>? **<title>** · Area: <area> · Done when: <one line>  (yes / edit / no)
   Several ideas → one numbered list.
2. On yes: **Find** (duplicates). Match → "Already tracked as ENG-24. Add a comment instead?"
3. **Create** with the Area and `idea_label`, in the backlog. Use the shared card format; `Source:` is the file or topic you were on.
4. Reply in one line: `Created <ID>: <title>` and the link.

## /ideas (review)

1. **List ideas**: open cards with `idea_label`, grouped by Area, oldest first.
2. For each, offer one of: **promote** (remove the idea label, set priority and bucket), **merge** into another card, **drop** (cancel), or **keep**.
3. Apply only what the user picks (tracker file's **Promote / merge / cancel**).
