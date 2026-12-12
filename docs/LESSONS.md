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

## Repo hygiene

**Check the repo name before you push.**
We created `board-snyc` by mistake. GitHub redirects after a rename, but install commands and links in docs should use the final name from day one.
