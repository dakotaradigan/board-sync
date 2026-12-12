# board-sync

**Keep your Linear or Jira board up to date while you code with an AI agent.**

Ideas show up mid-session: "we should also cache this", "later, add a judge for that". They get lost in chat history, and the board drifts away from the code.

board-sync is an agent skill that fixes that:

- **Captures ideas.** When you say an idea, the agent asks once, then creates a card under the right heading.
- **Links PRs to cards.** When you open a PR, it checks which cards the PR finishes and offers to link them, so your tracker moves the card for you.
- **Flags drift.** Ask "is my board up to date?" and it lists merged work whose card is still open, and cards that went quiet.
- **Imports your plans.** It finds roadmaps, plan docs, and TODO lists already in the repo and offers their open items as cards.
- **Remembers the plan.** Cards sit in Now, Next, and Later buckets, and a roadmap page keeps the why, the order, what shipped, and the decisions. Ask "where am I?" for a five-line status.
- **Sets itself up.** No board yet? It walks you through connecting Linear or Jira and can create the board. Several boards? It lists them and asks which one this repo belongs to.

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
 (opens PR)                    ──▶   6. "This PR also covers
                                         ENG-24. Link it?"
                                                                    ──▶  PR opened → In Progress
                                                                          PR merged → Done
                                                                          (your tracker's GitHub
                                                                           integration does this)
 "/board-sync"                 ──▶   8. compares merged work to
                                         open cards, suggests fixes
```

**Important:** board-sync does not watch GitHub itself. Linear's GitHub integration, and Jira's "GitHub for Jira" app plus an Automation rule, already move a card when a PR with its ID opens or merges. board-sync makes sure the right IDs end up in your branches and PRs, and catches the ideas that never had a card.

### Commands

| Say | What happens |
|---|---|
| Any idea in normal chat | The agent asks before it creates a card |
| `/idea <text>` | Same as above, on purpose |
| `/ideas` | Lists open idea cards by Area. You can promote, merge, or drop each one |
| `/board-sync` | Lists merged work with open cards, and stale In Progress cards |
| `/board-sync status` or "where am I?" | Five-line status: Now, just shipped, blocked, ideas waiting, drift |
| `/board-sync setup` | Connects the tracker, picks or creates this repo's board, and writes the config |
| `/board-sync import` | Finds roadmap, plan, and TODO docs and offers their open items as cards |

---

## Install

### 1. Add the skill

**Claude Code (plugin):**
```
/plugin marketplace add dakotaradigan/board-sync
/plugin install board-sync@board-sync
```

**Any agent (copy the folder):** copy `skills/board-sync/` into your agent's skills folder. Common spots (check your agent's docs):
- Claude Code: `.claude/skills/board-sync/`
- Codex: `.agents/skills/board-sync/` ([docs](https://developers.openai.com/codex/skills))
- VS Code: `.github/skills/board-sync/` ([docs](https://code.visualstudio.com/docs/agent-customization/agent-skills))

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
6. offer to import open items from planning docs.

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
| `idea_label` | Tags cards captured by the agent, so you can review them with `/ideas` |
| `ask_first` | Keep `true`. The agent asks before every create, link, or move |
| `roadmap_doc` | Name of the roadmap page: a Linear doc in the project, or a Confluence page (falls back to `ROADMAP.md`) |

See [`examples/`](examples/) for a full Linear and Jira config.

### 4. Connect GitHub to your board (once)

Setup walks you through this and then checks that it works. The agent can't click "Install" for you: it is a GitHub app install that only you can approve. Steps live in each tracker file:
- Linear: [`trackers/linear.md` > Connect GitHub](skills/board-sync/trackers/linear.md)
- Jira: [`trackers/jira.md` > Connect GitHub](skills/board-sync/trackers/jira.md)

To check, the agent looks for a linked PR on a card (Linear) or runs the JQL `development[pullrequests].all > 0` (Jira).

---

## What each step calls

The flow lives in `SKILL.md` and never names a tracker. Each tracker file maps the steps to that tracker's MCP tools.

| Step | Linear MCP | Atlassian (Jira) MCP |
|---|---|---|
| Check connection | `whoami` | `atlassianUserInfo`, `getAccessibleAtlassianResources` |
| List boards | `list_teams`, `list_projects` | `getVisibleJiraProjects` |
| Create a board | `save_project` | not possible over MCP: the agent gives you the steps |
| Check the GitHub link | `get_issue` (looks for a PR attachment) | `searchJiraIssuesUsingJql` with `development[pullrequests].all > 0` |
| Set up Areas | `list_issue_labels`, `save_issue_label` | labels need no setup; components need an admin |
| Find duplicates | `list_issues` with `query` | `searchJiraIssuesUsingJql` |
| Create a card | `save_issue` (state Backlog, labels Area + Idea) | `createJiraIssue` (labels or components) |
| Add a comment | `save_comment` | `addCommentToJiraIssue` |
| List ideas | `list_issues` with `label` | `searchJiraIssuesUsingJql` with `labels = "Idea"` |
| Promote / merge / cancel | `save_issue` (`removeLabels`, `duplicateOf`, `state`) | `editJiraIssue`, `createIssueLink`, `transitionJiraIssue` |
| Move (sync fix only) | `save_issue` with `state` | `getTransitionsForJiraIssue`, `transitionJiraIssue` |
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
skills/board-sync/
  SKILL.md               # the flow: spot, ask, dedupe, create, link, review, sync check
  setup.md               # first run: connect, pick or create the board, write config
  import.md              # turn roadmap, plan, and TODO docs into cards
  config.example.yml     # template for .board-sync.yml
  trackers/
    linear.md            # Linear MCP calls for each step
    jira.md              # Atlassian MCP calls for each step
docs/
  LESSONS.md             # real setup problems and fixes
examples/
  linear.board-sync.yml
  jira.board-sync.yml
```

### Add another tracker

Copy `trackers/linear.md` to `trackers/<name>.md`, and fill in each section (Who am I, List boards, Create board, Save to config, Connect GitHub, Verify GitHub link, Find, Create, Comment, List ideas, Promote / merge / cancel, Move, Link keyword, Partial link) with that tracker's tools. Then set `tracker: <name>` in your config. GitHub Projects and Asana are good next ones.

---

## License

MIT
