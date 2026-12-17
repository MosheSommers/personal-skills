---
name: slack-review
description: >-
  Ask for a code review on Slack in Moshe's voice, then post it as him after
  he approves a preview. Use when Moshe says "slack review", "/slack-review",
  "ask for review on this PR", or "post a review request for above".
---

# Slack review request

Usage: `/slack-review [PR urls or numbers] [to #channel] [@reviewer, only if wanted]
[priority note]`

Read `../slack-send/style.md` first, then follow the preview and send rules
in `../slack-send/SKILL.md` (steps 2 and 3). This file only covers the body.

## Gather

- PRs: use the ones given. Otherwise use the PRs opened or pushed in this
  conversation. Otherwise run `gh pr view --json url,title,body,isDraft` in
  each repo that has a branch for this work. Use full URLs only.
- Channel: default `#eng` (`CBD85QQTY`). Use another one only when Moshe names
  it.
- Reviewer: tag no one by default; posting in the eng channel is enough.
  Never tag the eng group. Tag a person (`<@USERID>`) only when Moshe names
  them.
- Read each PR's description to find the one thing a reviewer must know
  (merge order, a risky area, "nothing user facing", behind a flag).

## Body

1. One line: what it does in plain words, plus a priority or reason when there
   is one ("Low priority", "would be nice to get in before demo", "so we can
   start testing in prod").
2. One bullet per PR, in merge order: repo label, full link, then a few words
   on what that PR does.
   `• API - <url> - <quick description>`
   Labels: `Migration`, `API`, `Client`, `Slack`, `Teams`, `Infra`.
3. At most one more line for something the reviewer must know, such as merge
   order or that Moshe can't approve it himself.

Add one or two random emojis, low-key: at the end of a line, never at the
start of every bullet. Pick something unexpected (`:otter:` `:teapot:`
`:cactus:` `:kite:` `:dumpling:`), not the same ones every time.

No summary of the diff, no test counts, no screenshots unless Moshe asks.

Example:

```
Small fix for the invite bug where context wasn't getting passed along. Low priority :cactus:
• API - https://github.com/cloverleaf-coach/cloverleaf-api/pull/3329 - passes the invite context through on create
```

Several PRs:

```
Adds dynamic booth numbers for conferences :tent:
• Migration - https://github.com/... - new booth column
• API - https://github.com/... - saves and returns the booth
• Client - https://github.com/... - shows it on the conference page :otter:
Migration goes first
```

Re-review:

```
Addressed most of the comments if you could do another review
• API - https://github.com/... - split the transaction, added the E2E
• Client - https://github.com/... - delete button is back :teapot:
```
