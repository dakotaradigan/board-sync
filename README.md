# board-sync

**Keep your Linear or Jira board up to date while you code with an AI agent.**

Ideas show up mid-session: "we should also cache this", "later, add a judge for that". They get lost in chat history, and the board drifts away from the code.

board-sync is a pack of small agent skills that fixes that. They share one config file and work with **Linear** or **Jira**.

## Skills

| Skill | Say | What it does | For |
|---|---|---|---|
| **board-sync** | `/board-sync setup`, `/board-sync doctor`, "where am I?" | Connects your tracker and picks this repo's board. Doctor checks every link in the chain. Status gives five lines: Now, shipped, blocked, ideas, drift. Keeps the roadmap page. | Everyone |
| **idea** | "we should also…", `/idea`, `/ideas` | Spots ideas in chat and asks before it makes a card. Reviews open ideas: promote, merge, or drop. | Everyone |
| **spec-to-cards** | `/spec-to-cards docs/PRD.md`, "import my roadmap" | Turns a PRD or spec into an epic and cards, each with acceptance criteria. Also imports open items from roadmap, plan, and TODO docs. Skips what's already on the board or shipped. | PMs |
| **done-check** | before a PR, `/done-check` | Checks the diff against the card's "Done when" criteria. All met → the PR closes the card. Some met → a partial link, so the card stays open. | Engineers |
| **standup** | `/standup` | What moved yesterday, what's in progress, what's blocked, from the board plus git. Ready to paste into Slack. Read only. | Both |
| **release-notes** | `/release-notes` | Turns cards finished since the last tag into user-facing notes grouped by Area, cross-checked with merged PRs. | PMs |
| **clean** | `/clean`, "is my board up to date?" | Flags stale cards, duplicates, cards with no Area, cards with no criteria, and merged work whose card is still open. Asks before it fixes any. | Both |
| **bug-capture** | `/bug-capture`, "file a bug for this" | Turns an error, failing test, or CI failure into a bug card with steps to reproduce, expected vs actual, and the file and line. | Engineers |

In Claude Code, plugin skills are also namespaced: `/board-sync:standup`.

It never changes your board without a yes.

Works in any coding agent that reads Agent Skills (`SKILL.md`): **Claude Code, Codex, and VS Code (Copilot agent mode)**.

---

## How it works

```
 you, mid-session                     the agent                         your board
 ─────────────────                    ─────────                         ──────────
 "we should also add a retry   ──▶   1. spots the idea
  here later"                         2. asks: "Add to Linear?
                                         Add retry on deploy ·
                                         Area: Chat · Done when: ..."
 "yes"                         ──▶   3. searches for a duplicate   ──▶  (search)
                                      4. creates the card           ──▶  Backlog: ENG-31
                                                                          labels: Chat, Idea
 "build ENG-31"                ──▶   5. branch eng-31-add-retry
                                         PR body "Fixes ENG-31"
 (opens PR)                    ──▶   6. done-check: 3 of 3 criteria
                                         met. "Also covers ENG-24.
                                         Link it?"
                                                                    ──▶  PR opened → In Progress
                                                                          PR merged → Done
                                                                          (your tracker's GitHub
                                                                           integration does this)
 "/clean"                      ──▶   8. compares merged work to
                                         open cards, suggests fixes
```

**Important:** board-sync does not watch GitHub itself. Linear's GitHub integration, and Jira's "GitHub for Atlassian" app plus an Automation rule, already move a card when a PR with its ID opens or merges. board-sync makes sure the right IDs end up in your branches and PRs, and catches the ideas that never had a card.

---

## Install

### 1. Add the skill

**Claude Code (plugin):**
```
/plugin marketplace add dakotaradigan/board-sync
/plugin install board-sync@board-sync
```

**Any agent (copy the folders):** copy **everything inside `skills/`** into your agent's skills folder. The skills read shared files from `board-sync/`, so keep the folders side by side. Common spots (check your agent's docs):
- Claude Code: `.claude/skills/`
- Codex: `.agents/skills/` ([docs](https://developers.openai.com/codex/skills))
- VS Code: `.github/skills/` ([docs](https://code.visualstudio.com/docs/agent-customization/agent-skills))

Want fewer skills? Delete the folders you don't need. Keep `board-sync/`.

### 2. Connect your tracker's MCP server

- Linear: [Linear MCP](https://linear.app/docs/mcp)
- Jira: [Atlassian Remote MCP](https://www.atlassian.com/platform/remote-mcp-server)

### 3. Run setup

Type `/board-sync setup` (or just start working; the agent runs setup the first time). It will:
1. check that your tracker's MCP server is connected, and tell you how to connect it if not,
2. list your boards and ask which one this repo uses (or offer to create one),
3. suggest Areas from your board's labels, your folders, and your plan docs,
4. walk you through connecting GitHub to the board, then check it works,
5. write `.board-sync.yml` at the repo root. Commit it so your team and other agents use the same board,
6. offer to import open items from planning docs (with `spec-to-cards`).

Later, `/board-sync doctor` re-checks all of this and tells you what broke.

The config looks like this:

```yaml
tracker: linear          # linear | jira

linear:
  team: ENG              # the prefix on card IDs, like ENG-12
  project: My App        # optional: Linear project for new cards

jira:
  site: yourcompany.atlassian.net
  project: ABC           # the prefix on issue keys, like ABC-12
  issue_type: Task       # issue type for new cards
  area_field: labels     # labels | components

areas: [Features, Evals, Bugs, Docs]   # the headers on your board; one per card
idea_label: Idea                       # marks cards this skill created
ask_first: true                        # always ask before changing the board
roadmap_doc: Roadmap                   # the roadmap page the agent keeps up to date
```

| Field | What it does |
|---|---|
| `tracker` | Which tracker file the agent reads: `trackers/linear.md` or `trackers/jira.md` |
| `linear.team` / `jira.project` | Where new cards go, and the ID prefix the agent looks for in branches and PRs |
| `linear.project` | Optional Linear project, so one team can hold many repos |
| `jira.issue_type` | The Jira issue type for new cards |
| `jira.area_field` | Put Areas in Jira labels (no setup) or components (an admin creates them first) |
| `areas` | Your board's headers. Each card gets exactly one. Group your board by this to see them |
| `idea_label` | Tags cards captured by the `idea` skill, so you can review them with `/ideas` |
| `ask_first` | Keep `true`. The agent asks before every create, link, or move |
| `roadmap_doc` | Name of the roadmap page: a Linear doc in the project, or a Confluence page (falls back to `ROADMAP.md`) |

See [`examples/`](examples/) for a full Linear and Jira config. To try `spec-to-cards` on your own board, run it on [`examples/specs/share-a-chat.md`](examples/specs/share-a-chat.md), then cancel the cards it makes.

### 4. Connect GitHub to your board (once)

Setup walks you through this and then checks that it works. The agent can't click "Install" for you: it is a GitHub app install that only you can approve. Steps live in each tracker file:
- Linear: [`trackers/linear.md` > Connect GitHub](skills/board-sync/trackers/linear.md)
- Jira: [`trackers/jira.md` > Connect GitHub](skills/board-sync/trackers/jira.md)

To check, the agent looks for a linked PR on a card (Linear) or runs the JQL `development[pullrequests].all > 0` (Jira).

---

## What each step calls

The skills never name a tracker. Each tracker file maps a named step to that tracker's MCP tools.

| Step | Linear MCP | Atlassian (Jira) MCP |
|---|---|---|
| Check connection | `whoami` | `atlassianUserInfo`, `getAccessibleAtlassianResources` |
| List boards | `list_teams`, `list_projects` | `listJiraProjects` (via `executeRead`) |
| Create a board | `save_project` | not possible over MCP: the agent gives you the steps |
| Check the GitHub link | `get_issue` (PR attachment) | JQL `development[pullrequests].all > 0` |
| Find duplicates | `list_issues` with `query` | `searchJiraIssuesUsingJql` with `text ~` |
| Create a card / bug | `save_issue` | `createJiraIssue` |
| Create an epic + children | parent card + `save_issue` `parentId` | `createJiraIssue` type Epic + `parent` |
| Read a card's criteria | `get_issue` | `getJiraIssue` |
| Recent moves (standup) | `list_issues` `updatedAt`, `stateHistory` | JQL `status CHANGED AFTER -1d` |
| Done since (release notes) | `list_issues` `completedAt` | JQL `statusCategory = Done AND resolved >= "<date>"` |
| Stale, no Area (clean) | `list_issues` + filter | JQL `updated <= -14d`, `labels is EMPTY` |
| Blocked | `Blocked` label or `blockedBy` relation | JQL `flagged is not EMPTY` |
| Who moved it (doctor) | `stateHistory` vs PR merge time | `listJiraIssueChangelogs` (author "Automation for Jira") |
| Move | `save_issue` `state` | `transitionJiraIssue` `targetStatus` |
| Link a PR | `Fixes ENG-31` in the PR body | `ABC-31` in the PR title and branch |

---

## Lessons learned

See [docs/LESSONS.md](docs/LESSONS.md) for real setup mistakes and fixes (GitHub link timing, automations, Jira key rules, connector issues).

---

## Repo layout

```
.claude-plugin/
  plugin.json            # Claude Code plugin manifest
  marketplace.json       # lets Claude Code install it from this repo
skills/
  board-sync/            # core: setup, doctor, status, roadmap, shared rules
    SKILL.md
    setup.md             # first run + doctor checks
    config.example.yml   # template for .board-sync.yml
    trackers/
      linear.md          # Linear MCP calls for each named step
      jira.md            # Atlassian MCP calls for each named step
  idea/SKILL.md
  spec-to-cards/SKILL.md
  done-check/SKILL.md
  standup/SKILL.md
  release-notes/SKILL.md
  clean/SKILL.md
  bug-capture/SKILL.md
docs/
  LESSONS.md             # real setup problems and fixes
examples/
  linear.board-sync.yml
  jira.board-sync.yml
  specs/share-a-chat.md  # example spec to test spec-to-cards
```

### Add another tracker

Copy `trackers/linear.md` to `trackers/<name>.md`, and fill in each `##` section (setup steps, Find, Create, Get card, Create epic, Create child, Create bug, Recent moves, Done since, Stale, No Area, Who moved it, Link keyword, and the rest) with that tracker's tools. Then set `tracker: <name>` in your config. GitHub Projects and Asana are good next ones.

---

## License

MIT
