# Jira

Tools come from the official Atlassian MCP server (https://mcp.atlassian.com/v2/mcp). It has two kinds of tools:
- **Primary tools** you call directly: `atlassianUserInfo`, `getAccessibleAtlassianResources`, `createJiraIssue`, `editJiraIssue`, `getJiraIssue`, `searchJiraIssuesUsingJql`, `transitionJiraIssue`, `addOrEditJiraIssueComment`, `searchConfluence`, `createConfluenceContent`, `updateConfluenceContent`.
- **Operations** you run through `executeRead` / `executeWrite` with a `name` (for example `executeRead({name: "listJiraProjects", cloudId, inputs})`). If a name below is not found, call `discover` with what you want to do; operation names change between server versions.

Pass `cloudId` on every call. The site hostname (`yourcompany.atlassian.net`) works as the `cloudId`.

## Who am I
`atlassianUserInfo`, then `getAccessibleAtlassianResources` for the site list. Works → connected. Several sites → ask which one.

## List boards
`executeRead` → `listJiraProjects` for the site. Show each project's key and name. A Jira "board" here means a project.

## Create board
Atlassian MCP can't create Jira projects (it can only create company-managed boards from a filter, which doesn't help a new user). Tell the user: in Jira, Projects > Create project > Scrum or Kanban, then give its key. Wait for the key.

## Save to config
`jira.site` = site URL, `jira.project` = project key. Ask for `jira.issue_type` from `executeRead` → `listJiraProjectIssueTypesMetadata` (suggest Task). Note the statuses with `executeRead` → `listJiraStatuses` (`mode: project`); the Automation rule needs the exact Done and In Review names.

## One-time setup
- `getAccessibleAtlassianResources` to get the `cloudId` for `jira.site`. Use it on every call.
- Areas: with `area_field: labels`, nothing to create (Jira makes labels on first use). With `area_field: components`, a project admin must create one component per Area first.

## Connect GitHub
Needs a Jira site admin and a GitHub org owner (or the repo owner).

1. Install the app. Its current name is **GitHub for Atlassian** (it used to be "GitHub for Jira"). In Jira: **Apps > Explore more apps**, search **GitHub for Atlassian**, then **Get app > Get it now**.
   - Don't use **Settings > Applications > DVCS accounts**. That page only offers "Link Bitbucket Cloud workspace". If you land there, click the small **Linking a GitHub.com account?** link, which sends you to the app.
2. Select **Get started** (or later: **Apps > Manage your apps > GitHub for Atlassian**). Choose **GitHub Cloud**, sign in to GitHub, and **Connect** your org or account. The Connect button shows only for org owners; others get a "send them a link" option. On GitHub, pick **Only select repositories** and add this repo.
3. Add the move rule with Jira Automation. The agent can't do this step: the Atlassian MCP server has no automation tools. (If the user won't add a rule, skip it and use the **Move** step after each merge.) There is no ready-made template for pull requests, so build it from scratch:
   1. Open the project, then **Space settings > Automation** (older sites: **Project settings > Automation**).
   2. **Create flow > from scratch** (older sites: **Create rule**).
   3. Trigger: search **Pull request merged** and pick it.
   4. The editor may add a **Work item fields condition** on its own. Delete it, or the rule never fires.
   5. **+ > Add an action > Transition work item**, and pick **Done**.
   6. Rename the rule (for example "PR merged → Done") and select **Enable**.
   - Optional second rule, same steps: trigger **Pull request created** → transition to **In Review** (or **In Progress** if the project has no review status).
4. Say "done".

Keys: Jira links a branch, commit, or PR when the issue key (`ABC-12`) is in the branch name, the commit message, or the PR title. Smart commits are optional: a commit message like `ABC-12 #comment fixed retry #done` comments and transitions the issue, but only when the commit email matches a Jira user.

Docs: https://support.atlassian.com/jira-cloud-administration/docs/integrate-with-github/

## Verify GitHub link
1. `searchJiraIssuesUsingJql` with `project = <project> AND development[pullrequests].all > 0 ORDER BY updated DESC`.
2. Any result → pass (Jira sees PRs). Show one: "ABC-12 shows PR #34."
   After a merge, check the move too: `executeRead` → `listJiraIssueChangelogs` on the card. A status change by **Automation for Jira** means the rule works.
3. No result but a PR with a key exists: the repo isn't in the app's repo list, the key is only in the PR body (Jira reads branch, commit, and title), or the app's first backfill is still running (it can take a while on big repos). Check again later.
4. If no PR exists yet, say the check will run after the first PR.

## Find (duplicates)
`searchJiraIssuesUsingJql` with
`project = <project> AND statusCategory != Done AND text ~ "<key words>"`.

## Create
`createJiraIssue` with `cloudId`, `projectKey`, `issueType: <issue_type>`, `summary`, `description` (markdown is fine), and
- `labels: [<area>, <idea_label>]` when `area_field: labels`, or
- `labels: [<idea_label>]` plus `fields: [{name: "Components", value: [<area>]}]` when `area_field: components`.
Labels can't contain spaces: write `Fit-map`, not `Fit map`.
The result has the key (like ABC-31). Branch name: `ABC-31-short-title`.

## Comment
`addOrEditJiraIssueComment` with the issue key and the text.

## List ideas
`searchJiraIssuesUsingJql` with `project = <project> AND labels = "<idea_label>" AND statusCategory != Done ORDER BY created ASC`. Group by Area.

## Promote / merge / cancel
- Promote: `editJiraIssue` to remove the idea label and set priority.
- Merge: `executeWrite` → `createJiraIssueLink` with `linkType: "Duplicate"`, then cancel the duplicate.
- Cancel: `transitionJiraIssue` with `targetStatus: {name: "<won't do status>"}`. Simple projects have no such status: ask, then use Done with a comment, or delete in Jira by hand.

## Move (only for a clean fix)
`transitionJiraIssue` with `targetStatus: {name: "<status>"}`. No transition lookup is needed; it returns the status the card landed in.

## Buckets
Labels `now`, `next`, `later` (no setup). If the team plans with versions or epics instead, ask and use those. Set with `editJiraIssue`.

## Roadmap page
A Confluence page, if the site has Confluence: find with `searchConfluence`, create with `createConfluenceContent`, edit with `updateConfluenceContent`. No Confluence: keep `ROADMAP.md` in the repo and edit it through a PR.

## Link keyword
Put the key in the PR title and branch name: `ABC-31`. Jira has no closing keyword; the Automation rule moves it on merge.

## Partial link
Mention the key in the PR body only ("Related: ABC-31") and leave it out of the title and branch, or skip the merge rule for this card.

## Get card
`getJiraIssue` with `issueIdOrKey` and `view: "evidence"`. The `Done when` part is in the description.

## Create epic
`createJiraIssue` with `issueType: "Epic"`, `projectKey`, `summary`, `description`, and the Area label (or component).

## Create child
`createJiraIssue` like **Create**, plus `parent: <epic key>`, and without `idea_label`. Works in team-managed and company-managed projects.

## Create bug
`createJiraIssue` like **Create**, with `issueType: "Bug"` and labels `[<area>]` (no idea label). If the project has no Bug type (check `listJiraProjectIssueTypesMetadata`), use `jira.issue_type` with a `Bug` label.

## Edit labels
`editJiraIssue` with the issue key and the new labels (or components).

## Recent moves
`searchJiraIssuesUsingJql` with `project = <project> AND status CHANGED AFTER <window start, like -1d or "2026-12-11">`, fields `summary, status, assignee`. For the exact path, `executeRead` → `listJiraIssueChangelogs`.

## In progress and blocked
- In progress: `project = <project> AND statusCategory = "In Progress"`.
- Blocked: `project = <project> AND flagged is not EMPTY`. Add `OR status = "<name>"` only if the project has a blocked status: JQL fails on a status name the project doesn't have, so check `listJiraStatuses` first.

## Done since
`project = <project> AND statusCategory = Done AND resolved >= "<YYYY-MM-DD>" ORDER BY resolved DESC`, fields `summary, labels, description`.

## Stale
- `project = <project> AND statusCategory = "In Progress" AND updated <= -14d`
- `project = <project> AND statusCategory = "To Do" AND updated <= -90d`

## No Area
With `area_field: labels`: `project = <project> AND statusCategory != Done AND (labels is EMPTY OR labels not in (<areas, comma-separated>))`. JQL's `not in` skips cards with no labels, so keep the `is EMPTY` part. Then check results for cards with two Areas. With components: use `component is EMPTY`.

## Who moved it
`executeRead` → `listJiraIssueChangelogs`. The status change's author is **Automation for Jira** when the rule moved it.
