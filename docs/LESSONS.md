# Lessons learned

Real problems from the first installs, and how to avoid them. Add yours with a PR.

## GitHub link

**A PR opened before you connect GitHub won't move its card.**
Linear's PR automations run on PR events (opened, merged), not when a PR gets linked later. Our first test PR linked to its card after the install, but the card stayed in Backlog until the PR merged.
→ Connect GitHub during setup, *before* the first PR. If a PR came first, its merge still moves the card.

**Linked is not the same as moving.**
A card can show the PR and still not change status. That means the team's PR automations are off.
→ Verify both: the PR shows on the card, *and* the card's status changed. Linear: team settings > Workflows & automations.

**Old PRs don't link by themselves.**
→ Edit the PR description (add and remove a space). Linear re-reads it within a minute.

**Put the card ID in the branch, the title, and the body.**
Linear reads all three. Jira reads the branch, commits, and title, but *not* the body. `Fixes ABC-12` in the body alone does nothing in Jira.

## Tracker setup

**The agent can't connect GitHub for you.**
It's a GitHub app install that only you can approve. The agent gives you the steps with your links filled in, then checks that it worked.

**Settings pages are hard to reach on a phone.**
Linear and Jira admin settings are built for desktop. Do the one-time GitHub and automation setup on a computer.

**Linear's MCP can't create teams or saved views. Jira's MCP can't create projects.**
The agent can create a Linear project, labels, milestones, and docs. For the rest it gives you the clicks.

**Use one Area per card, and expect to add one.**
Our first real card ("install this tool") fit none of the Areas we picked from the product. We added a Tooling Area. Leave room for work that isn't a product feature.

## Importing plans

**Old plan docs are half done.**
Our eval plan listed 8 open items: 4 were already on the board and 2 had shipped. The import checks the board for duplicates and the code and `git log` for shipped work, and marks the rest "status unclear" instead of guessing.

**Skip checklists in reference docs.**
A how-to guide's `- [ ]` list is a method, not open work. The import now skips framework and template docs.

## MCP connectors

**An Atlassian connector on the old endpoint can fail.**
Atlassian's `/v1/mcp` endpoint is deprecated (removal 2027-03-01). If Jira calls fail with "We are having trouble completing this action", remove the connector and add the official Atlassian one again (it uses `https://mcp.atlassian.com/v2/mcp`), then sign in.

**Tool names change between Atlassian MCP versions.**
Our Jira guide used the old server's names (`getVisibleJiraProjects`, `addCommentToJiraIssue`, `getTransitionsForJiraIssue`). The official v2 server keeps about a dozen primary tools and puts the rest behind `discover` + `executeRead` / `executeWrite` (for example `listJiraProjects`, `createJiraIssueLink`). `createJiraIssue` takes `issueType`, not `issueTypeName`.
→ If a tool name isn't found, call `discover` with the goal ("list jira projects") and use the name it returns.

**Jira moves no longer need a transition lookup.**
`transitionJiraIssue` takes `targetStatus: {name: "Done"}` and returns the status the card landed in.

## Jira

**"GitHub for Jira" is now "GitHub for Atlassian".**
Search for the new name in **Apps > Explore more apps**. Old guides and Marketplace links still use the old name.

**The agent can't create Jira Automation rules.**
The Atlassian MCP server (v2, December 2026) has no automation operations: `discover` finds nothing to create or list rules. So the "PR merged → Done" rule is a manual step, or the agent moves the card itself after the merge (the **Move** step).

**No automation template covers pull requests.**
We looked for a "PR merged" template and found none. Build the rule from scratch: **Space settings > Automation > Create flow > from scratch**, trigger **Pull request merged**, action **Transition work item > Done**, then rename and **Enable**.

**The rule editor can add a condition you didn't ask for.**
After we picked the trigger, the editor added a **Work item fields condition**. Delete it before you add the action.

**The DVCS accounts page is a dead end for GitHub.**
**Settings > Applications > DVCS accounts** only offers "Link Bitbucket Cloud workspace". Use the small **Linking a GitHub.com account?** link, or go straight to **Apps > Explore more apps > GitHub for Atlassian**.

**Jira now says "spaces" for projects.**
Menus read **Space settings**, not **Project settings**. Guides written before 2025 use the old word.

**It works within seconds once set up.**
Our Jira test PR had `AR-1` in the branch, commit, and title. On merge, the card showed the PR and moved to Done 5 seconds later. The change log named **Automation for Jira** as the author, which proves the rule did it and not a person.
→ Check the card's change log after the first merge, not only its status.

**Jira shows your CI runs on the card too.**
GitHub for Atlassian also sent our two GitHub Actions runs to the card's Development panel. Nothing to set up.

**Jira labels can't have spaces.**
An Area like `Fit map` must be written `Fit-map` as a Jira label.

## Building the skill pack

**Small skills that share one folder need to travel together.**
The pack splits into 8 skills, but only `board-sync/` holds the config template, setup, and tracker files. The others read `../board-sync/`. Copying one skill folder alone breaks it.
→ Install by copying everything in `skills/`. `/board-sync doctor` checks that the folders sit side by side.

**Write "Done when" on every card.**
`done-check`, `clean`, and `release-notes` all read it. A card without criteria can only be closed on a guess.

**JQL fails on a status name the project doesn't have.**
`status = Blocked` returned an error on a simple Jira project with no Blocked status. Use `flagged is not EMPTY` for blocked cards, and check `listJiraStatuses` before you add a status name.

**JQL `labels not in (...)` skips cards with no labels.**
To find cards with no Area, write `labels is EMPTY OR labels not in (...)`.

**Linear has no epics and doesn't say who moved a card.**
Use a parent card with sub-issues (`parentId`) as the epic. `stateHistory` shows when a card moved but not who moved it, so the doctor compares the Done time with the PR's merge time.

**Linear can't filter "not updated since".**
`list_issues` filters by "updated after" only. To find stale cards, sort by `updatedAt` and keep the old ones.

## Write skills (live test on Linear, December 2026)

We ran `spec-to-cards`, `clean`, `bug-capture`, `done-check`, and `release-notes` against a real board and repo.

**Old plan docs say they are old. Read the banner.**
The repo's biggest plan had 30+ unchecked boxes, but its first lines said "Status: historical, implemented". A naive import would have made 30 cards for shipped work.
→ `spec-to-cards` reads the status line at the top of each doc and skips records.

**Most repos have no open spec.**
Every plan doc in our repo was finished. To test, we wrote an example spec (`examples/specs/share-a-chat.md`) with two planted traps: one item that already shipped and one already on the board. The skill caught both.
→ Use the example spec to try the skill on your own board, then cancel the cards.

**A spec's feature can already be one card.**
Our Now card "Add a pre-ship eval gate" was the whole feature in one line. The skill would have said "already tracked" and stopped.
→ Offer the existing card as the epic and add the pieces under it.

**Child cards don't inherit the epic's bucket.**
Linear sub-issues start with no milestone. → Set the same bucket on every card in the batch.

**Linear search returns closed cards.**
`list_issues` has no "not done" filter. Our duplicate search for "shared link" returned the canceled welcome card. → Ask for `statusType` and drop completed and canceled cards yourself.

**Backfilled cards have no ID in git.**
Cards created after the work link their PR, but the branch name has no card ID. Release notes that only read `git log` missed all 4 done cards.
→ Match cards to PRs both ways: IDs in PRs, and PR links on cards.

**Most PRs have no card. That's fine.**
37 PRs merged in 14 days; 6 had a card. Release notes put the rest under each Area from the PR title. Don't make cards after the fact just to fill the notes.

**Linear's branch name has your user name in front.**
`gitBranchName` came back as `dakotaradigan/dak-32-share-a-chat`. Linear still matches the ID. Keep it as is.

**Silent bugs need a repro too.**
`bug-capture` found 24 tests that CI never ran: CI only looked in `backend/tests`. No error, no stack trace. The repro is the gap itself: what CI runs against what the repo has.

**Linear can take a minute or two to move a card after a merge.**
Our fix PR merged at 06:02:15. We checked the card 5 seconds and 60 seconds later: still In Progress. We blamed a second linked PR. We were wrong: the card moved to Done at 06:03:30, 75 seconds after the merge, on its own.
→ Wait 2 minutes before you call a card stuck. Then check `stateHistory`.

**A card ID in any PR body links that PR to the card.**
Our board-sync PR named the bug card while describing the test. Linear linked it to the card as a second PR. It didn't block the move, but the card now lists an unrelated PR.
→ Write a card ID only in the PR that does the card's work. In other PRs, describe the card in words.

**Installs go stale.**
The test repo still had the old one-skill install from before the pack. Nothing broke, so nobody noticed. → The doctor now compares the installed version with the latest release.

## Repo hygiene

**Check the repo name before you push.**
We created `board-snyc` by mistake. GitHub redirects after a rename, but install commands and links in docs should use the final name from day one.
