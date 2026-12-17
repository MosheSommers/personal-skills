---
name: slack-send
description: >-
  Write a Slack message in Moshe's own voice and post it as him after he
  approves a preview. Use when Moshe says "slack send", "/slack-send", "send a
  slack message about X to #channel", or "slack <channel> about above". For
  review requests use slack-review.
---

# Slack send

Usage: `/slack-send <channel or person> [about <topic> | about above]`

Read `style.md` in this folder before writing. Every message follows it.

## 1. Work out the parts

- Destination: a `#channel`, a channel ID, or a person. If none is given, ask.
  Never guess a channel.
  - Channel name → ID: `mcp__claude_ai_Slack__slack_search_channels`
    (`channel_types: public_channel,private_channel`). If the channel's topic
    or purpose says this kind of message belongs elsewhere, say so.
  - Person → user ID: `mcp__claude_ai_Slack__slack_search_users`. A DM uses
    the user ID as `channel_id`. "me" or "myself" is `U02RQSH5NHZ`.
  - Thread: if Moshe pastes a Slack message link, reply in that thread.
    Take `thread_ts` from the `p<digits>` part (put a `.` before the last 6
    digits).
- Topic:
  - "about above", "about this", "about that": the work just finished in this
    conversation. Say what changed and why it matters to the reader, plus
    any PR or artifact links from the session.
  - Anything else: the topic as given. Read what you need (PR, issue, thread)
    so the message is correct. Do not invent facts.

## 2. Preview

Show exactly this and stop:

```
To: #channel-name (C0123…)   [thread: <link> if a reply]
```
then the message body inside a code block, exactly as it will be sent.

Then ask: "Send?"

## 3. Send

- Send only when Moshe replies with a clear yes ("yes", "send", "ship it").
  Anything else is an edit: revise, show the new preview, ask again.
- Post with `mcp__claude_ai_Slack__slack_send_message` so it comes from
  Moshe's account. Pass `thread_ts` for replies and
  `unfurl_app_links: true` when the message has GitHub links.
- Never use `mcp__slack__*` or `mcp__slack-bot__*` to send: they post as a
  bot.
- After sending, reply with the message link and nothing else.
- One approval covers one message. Never send a second message, or to a
  second channel, without a new preview.
