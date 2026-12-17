# Personal skills

My custom agent skills.

| Skill | What it does |
| --- | --- |
| [capture](skills/capture/SKILL.md) | Turns mixed source files into a cited requirements list. |
| [slack-send](skills/slack-send/SKILL.md) | Writes Slack messages in my voice and sends after I approve a preview. |
| [slack-review](skills/slack-review/SKILL.md) | Prepares PR review requests in my voice and posts after approval. |

Each skill lives under `skills/<name>/SKILL.md`. Supporting files stay beside
it. Keep `slack-send` and `slack-review` together: the review skill uses the
send skill and its style guide.

The Slack skills reference the Slack tools available when they were authored
and require an authenticated Slack connection.
