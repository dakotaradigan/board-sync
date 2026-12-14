# Linear

Tools come from the Linear MCP server (https://mcp.linear.app). Names below are the tool names it exposes.

## Who am I
`whoami`. Works → connected. Tool missing → not connected.

## List boards
`list_teams`, then `list_projects` (add `team` if there are several teams). A board is a team + project pair. Show each project's name, team key, and summary. A team with no projects can be a board on its own.

## Create board
`save_project` with `name`, `addTeams: [<team key>]`, `lead: "me"`, and a one-line `summary`. Add the repo URL with `links`. Linear MCP can't create a team: if the workspace has no team, tell the user to create one in Linear (Settings > Teams) and wait.

## Save to config
`linear.team` = team key, `linear.project` = project name.

## One-time setup
- `list_issue_labels` for the team. For each Area missing, ask the user, then `save_issue_label` (a label group named `Area` with the areas inside it works well). Create the `idea_label` the same way.

## Connect GitHub
Needs a Linear admin and a GitHub org owner (or the repo owner, for a personal account). `<workspace>` is the URL slug from `whoami` (`workspace.url`).

1. Open https://linear.app/<workspace>/settings/integrations/github and click **Connect** (or **Enable**).
2. GitHub asks where to install the Linear app. Pick the account or org, then choose **Only select repositories** and add this repo. Click **Install**.
3. Back in Linear, on the same page, connect your personal GitHub account too (so PRs are linked to you).
4. Open https://linear.app/<workspace>/settings/teams/<TEAM>/workflow (team settings > Workflows & automations). Under **Pull request automations**, set:
   - On PR open (or draft PR open): **In Progress**
   - On PR merge: **Done**
5. Say "done".

Branch names: Linear links a PR when the card ID is in the branch name, the PR title, or the PR body (`Fixes DAK-12`, `Closes DAK-12`; `Part of DAK-12` links without closing). Each card's `gitBranchName` already has the ID.

## Verify GitHub link
1. Find a PR in this repo whose branch, title, or body has a card ID (for example, from `git log --merges`, or one the agent just opened).
2. `get_issue` for that card with fields `attachments, status`. A linked PR shows up as an attachment with a github.com/.../pull/... URL.
3. Linked → the GitHub link works. Then check the status:
   - The card moved (In Progress for an open PR, Done for a merged one) → pass.
   - Linked but not moved → the PR automations in step 4 of **Connect GitHub** are off, or the PR was opened before the install (automations fire on PR events, not on a late link). Ask the user to check step 4; the next PR event (merge) confirms it.
   Not linked:
   - The PR is older than the install: edit the PR description (add and remove a space). Linear re-reads it within a minute. Check again.
   - Still nothing: the repo is not in the Linear app's repo list (GitHub > Settings > Applications > Linear > Configure), or the ID's team prefix doesn't match.
4. If no PR exists yet, say the check will run after the first PR (see the core SKILL.md, rule 5).

## Find (duplicates)
`list_issues` with `team`, `query` = key words from the title, and fields `title, statusType, project`. `list_issues` has no "not done" filter, so drop results whose `statusType` is `completed` or `canceled` yourself. (A plain query returned the canceled welcome card "Set up your teams" as a match for "shared link".) Try two or three short queries: the search matches words, not meaning.

## Create
`save_issue` with `team`, `project` (if set), `title`, `description`, `state: "Backlog"`, `labels: [<area>, <idea_label>]`.
The result has `id` (like ENG-31), `url`, and `gitBranchName`. Use `gitBranchName` as the branch name when work starts. It may start with the user's name (`dakotaradigan/dak-32-share-a-chat`); keep it as is, Linear matches the ID anywhere in the name.

## Comment
`save_comment` with the issue ID and the text.

## List ideas
`list_issues` with `team`, `label: <idea_label>`, and fields `title, status, labels, createdAt`. Group by the Area label.

## Promote / merge / cancel
- Promote: `save_issue` with `removeLabels: [<idea_label>]` and a `priority`.
- Merge: `save_issue` with `duplicateOf: <other ID>`.
- Cancel: `save_issue` with `state: "Canceled"`.

## Move (only for a clean fix)
`save_issue` with `id` and `state` (for example "Done").

## Buckets
Project milestones named Now, Next, Later. Create with `save_milestone` (`project`, `name`) if missing, after a yes. Set a card's bucket with `save_issue` `milestone`.

## Roadmap page
A Linear document in the project. Find it with `list_documents` (`project`, `query: <roadmap_doc>`). Create with `save_document` (`project`, `title`). Edit with `save_document` `id` + `patch`, so the user's own edits stay.

## Link keyword
PR body: `Fixes ENG-31` (closes the card on merge).

## Partial link
PR body: `Part of ENG-31` (links without closing).

## Get card
`get_issue` with `id` and fields `title, description, status, labels, attachments, parentId, url`. The `Done when` part is in `description`.

## Create epic
Linear has no epic type. Use a parent card: `save_issue` with `team`, `project`, `title`, `description`, `state: "Backlog"`, `labels: [<area>]`. Its ID is the epic.

## Create child
`save_issue` like **Create**, plus `parentId: <epic ID>`, and without `idea_label`. Linear shows children as sub-issues of the epic.

## Create bug
`save_issue` like **Create**, with `labels: [<area>, "Bug"]` instead of the idea label. If the team has no `Bug` label, ask, then `save_issue_label`.

## Edit labels
`save_issue` with `id`, `addLabels`, and `removeLabels`. Don't use `labels`: it replaces the whole set.

## Recent moves
`list_issues` with `team`, `project`, `updatedAt: <window start, ISO date or -P1D>`, and fields `title, status, startedAt, completedAt, canceledAt, assignee`. A card moved in the window when one of those dates falls inside it. For the exact path (Backlog → In Progress → Done), `get_issue` with fields `stateHistory`.

## In progress and blocked
- In progress: `list_issues` with `team`, `project`, `state: "started"`.
- Blocked: cards with a `Blocked` label, or with an open `blockedBy` card (`get_issue` with `includeRelations: true`).

## Done since
`list_issues` with `team`, `project`, `completedAt: <ISO date>`, fields `title, description, labels, completedAt`. `list_issues` can't return `attachments`; for the PR links, **Get card** each one with fields `attachments`.

## Stale
`list_issues` with `team`, `project`, `state: "started"` (then again with `state: "backlog"`), `orderBy: "updatedAt"`, fields `title, updatedAt`. There is no "updated before" filter: keep the cards whose `updatedAt` is older than the limit.

## No Area
`list_issues` with `team`, `project`, fields `title, labels, statusType`. Keep open cards (`statusType` not completed or canceled) whose labels hold none of the `areas`, or two of them.

## Who moved it
`get_issue` with fields `stateHistory, attachments`. Linear doesn't record who moved a card. If the card entered Done within a few minutes of its linked PR's merge time, the GitHub integration moved it.
