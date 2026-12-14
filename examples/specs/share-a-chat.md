# PRD: Share a chat

> **Status: example spec.** Written to test `spec-to-cards` on the AI_Resume
> app (github.com/dakotaradigan/AI_Resume). It is not a commitment to build.
> It holds one item that already shipped and one that is already on the board,
> so a test run shows the skip and duplicate checks working.

## Problem

A recruiter chats with the resume agent, finds a good answer, and wants to
send it to the hiring manager. Today they copy and paste by hand, and the
pasted text loses the sources and the formatting.

## Goal

A recruiter can share one chat with one click. The person who gets it can read
the whole chat without the chat password.

## Users

- **Recruiter** (sender): on a laptop, mid-search, wants a link to paste into
  email or Slack.
- **Hiring manager** (reader): opens the link once, often on a phone.

## Requirements

1. **Share button.** Each chat has a "Share" button. It shows only after the
   first answer.
2. **Share link.** Share makes a read-only link to a snapshot of the chat as it
   is now. Later messages don't change the snapshot.
   - The link holds no visitor ID, session ID, or chat password.
   - Opening the link does not use the reader's free-chat quota.
3. **Read-only page.** The shared page shows each question and answer, with the
   answer's sources, in the site's light and dark themes. It works at 375 px
   wide with no side scroll.
4. **Copy as text.** Next to Share, "Copy as text" puts the chat on the
   clipboard as plain Markdown, sources included.
5. **Stop a long answer.** The user can stop an answer that is still coming in.
6. **Fast answers.** Answers start in under 3 seconds, so a shared chat feels
   live in a demo.
7. **Remove a link.** The sender can turn off a link they made, from the same
   browser.

## Out of scope

- Editing a chat before sharing it.
- Sharing a JD fit analysis (a later spec).
- Accounts or sign-in.

## Open questions

- How long does a link live? 7 days, 30 days, or until removed?
- Should the shared page offer "Ask your own question", which opens the chat?

## Success

- 1 in 5 chats with 3 or more questions gets shared within 30 days of launch.
- Zero shared pages leak a session ID or the chat password (checked by a test).
