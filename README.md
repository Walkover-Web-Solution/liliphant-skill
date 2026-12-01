# Liliphant skill: connect your conversations

An AI coding skill that writes the connection between your product's chats, support
conversations or email threads and [Liliphant](https://liliphant.com). Liliphant then reads each
conversation like a meeting: summary, open questions, promises, signals, with every point traced
to the message it came from.

You do not write the converter by hand. Give this skill to your AI coding tool, ask it to
"connect our conversations to Liliphant", and answer its two or three questions.

## Install

**Claude Code**: copy the `liliphant-conversations` folder into your repository's
`.claude/skills/` (or `~/.claude/skills/` for all your projects).

```bash
git clone https://github.com/Walkover-Web-Solution/liliphant-skill.git
cp -r liliphant-skill/liliphant-conversations your-repo/.claude/skills/
```

**Cursor, Codex, Copilot and others**: copy the folder anywhere in your repository and tell the
tool: "Read liliphant-conversations/SKILL.md and follow it."

## What you need

- A Liliphant company account, and an admin to create keys in **Settings → API keys**.
- A Send key for the converter; a Read key only if you show results in your product.

## What it builds

1. A converter from your conversations to Liliphant's one strict format.
2. Sending on close (or as messages arrive, if your product has no "closed" moment).
3. Optional: a one-time import of the last 30 days.
4. Optional: showing Liliphant's results in your product.

## What is in here

| Path | What |
|---|---|
| `liliphant-conversations/SKILL.md` | The steps the AI follows. |
| `references/format.md` | Every field, rule, reply and error. |
| `references/platforms.md` | Traps for Intercom, Zendesk, Freshdesk, WhatsApp, raw email and more. |
| `references/microservices.md` | When messages, people and files live in different services. |
| `references/history-import.md` | The 30-day import. |
| `references/read-results.md` | Showing results back in your product. |
| `schema/conversation.schema.json` | The format as JSON Schema. |
| `examples/` | Real-looking inputs and the exact body to send. |

## API

Writing the integration by hand instead? **[API.md](API.md)** is the whole API on one page:
keys, sending conversations, replies, the 30-day import, and reading results and charts back.
Every field in detail: the [Liliphant API docs](https://app.docstar.io/p/getting-started?collectionId=aD50r9xq3Sz7)
(sections API Keys and Conversations).
