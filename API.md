# Liliphant Conversations API

Send your product's chats and email threads to Liliphant. Liliphant reads each one like a
meeting (summary, open questions, promises, signals, each traced to the message it came from)
and gives the results back through the same API, so you can show them in your own product.

- Base URL: `https://meet-analyzer-api.50agents.com`
- Full reference (every field and reply): [Liliphant API docs](https://app.docstar.io/p/getting-started?collectionId=aD50r9xq3Sz7), sections **API Keys** and **Conversations**
- Want your AI coding tool to write the integration for you? Use the [skill](README.md).

## 1. Keys

An admin creates keys in Liliphant: **Settings → API keys → Create key**. The key is shown once.

| Key can | Use it for |
|---|---|
| **Send** | `POST /api/v1/conversations` (and `/check`) |
| **Read** | the read routes in section 6 |

Send it in the `x-api-key` header, from your server only. A key belongs to one company and
only ever reads or writes that company.

```bash
curl https://meet-analyzer-api.50agents.com/api/v1/key -H "x-api-key: $LILIPHANT_API_KEY"
# {"data":{"company":{"id":"…","name":"Acme"},"key":{"name":"Intercom sync","scopes":["send"]}}}
```

## 2. Send a conversation

`POST /api/v1/conversations`

```json
{
  "conversationId": "intercom-88213",
  "kind": "chat",
  "send": "complete",
  "status": "closed",
  "people": [
    { "id": "user_5512", "name": "Asha Rao", "email": "asha@client.com", "side": "theirs" },
    { "id": "lead_77", "side": "theirs" },
    { "id": "admin_7", "name": "Ravi Kumar", "email": "ravi@yourco.com", "side": "ours" },
    { "id": "fin", "name": "Fin", "side": "ours", "bot": true }
  ],
  "messages": [
    { "id": "m1", "from": "user_5512", "at": "2026-11-27T10:00:00Z", "text": "My invoice shows the Pro plan." },
    { "id": "m2", "from": "admin_7", "at": "2026-11-27T10:04:00Z", "text": "Fixing it, corrected invoice by Friday.",
      "attachments": [{ "type": "file", "url": "https://files.yourco.com/signed/abc", "name": "invoice.pdf" }] }
  ]
}
```

| Field | Rule |
|---|---|
| `conversationId` | Your id, stable. The same id again adds to the same conversation. |
| `kind` | `chat` or `email` |
| `send` | `complete` (the whole conversation) or `new_only` (only messages not sent before) |
| `status` | `closed`: read it now. `open`: still going, read once quiet (30 min chat, 2 h email). |
| `history` | Optional `true`, only for the one-time import of the last 30 days (section 5). |
| `title` | Optional. |
| `people[]` | `id` (your user id, the same in every conversation), `side` `ours`/`theirs`, `name`, `email`, optional `company`, `phone`, `role`. |
| | **ours**: name + email required. A bot: `"bot": true` + name, no email. |
| | **theirs**: email and name optional (a visitor). Liliphant links them once an email appears later. |
| `messages[]` | `id` (stable), `from` (a people id), `at` (ISO time **with zone**), `text`, optional `replyTo`, `attachments`. |
| `attachments[]` | `type` `voice` / `file` / `image`, `url` (https, works 24 h). Voice notes are transcribed, files read; over 5 MB is skipped. |

Limits: 200 people, 5,000 messages, 20 attachments a message, 20,000 characters a message, 2 MB a call.
Unknown fields are refused: send only what is listed here.

**Leave out:** private notes, system events (assigned, closed…), delivery receipts,
"we got your message" auto-replies, automatic notifications.

## 3. When to send

| Your product | Send |
|---|---|
| Has a "closed" moment (Intercom close, Zendesk solved) | On close: `complete` + `closed`. On the next close after a reopen, the same again. |
| Has none (WhatsApp, email) | New messages as they come: `new_only` + `open`. |

Resending is always safe. A conversation that has not changed answers `200 unchanged` and costs
nothing, even with freshly signed file links. When only new messages were added, Liliphant reads
only those, and closes earlier questions and promises they settle.

## 4. Replies

| Status | Meaning | Do |
|---|---|---|
| `202` `queued` / `preparing` / `open` | Kept. `open` carries `readAfter`. | Nothing. |
| `200` `unchanged` | Nothing new. | Nothing. |
| `400` `VALIDATION_FAILED` | `error.details` lists each wrong field, e.g. `messages.3.from`. | Fix the converter. Don't retry. |
| `401` / `403` | Missing, wrong, turned-off or read-only key. | Don't retry. |
| `413` | Over 2 MB. | Send `complete` in parts, then `new_only`. |
| `429` | Too many calls (120 a minute per key; history 30). | Wait `Retry-After` seconds. |
| `5xx` | Our side. | Retry with backoff. |

Each 2xx reply: `{ "data": { conversationId, meetingId, kind, version, messages, added, state, lane } }`.
Keep `meetingId`: the read routes use it.

**Status of one conversation:** `GET /api/v1/conversations/{conversationId}` (any key) →
`state`: `open`, `pending`, `preparing`, `processing`, `processed`, `skipped`, `failed` or `waiting`.

**Test without saving:** `POST /api/v1/conversations/check`, same body. Answers
`wouldBe: new | changed | unchanged` and counts. Nothing is saved or spent.

## 5. Import the last 30 days (optional, once)

Send each closed conversation whose last message is within 30 days, with `"history": true`,
`"status": "closed"`, `"send": "complete"`, one at a time. History is read in a slower lane
(live chats never wait), runs no automations, and has its own limit of 30 a minute. Older
ones are refused (`400`, path `history`). Open conversations go through the live path instead.

## 6. Read results (Read key)

All answer `{ "data": … }`. A Read key sees the whole company: call these from your server and
show results only to people allowed to see them.

| Route | Gives |
|---|---|
| `GET /api/v1/ui/meetings?limit=20` | Conversations and meetings, newest first: `meetings[]` (`id`, `name`, `kind`, `type`, `date`, `people`, `messageCount`, `status`). Next page: pass `nextCursor` back as `cursor` (null on the last page). Filters: `q`, `type`, `person`, `tag`, `teamId`. |
| `GET /api/v1/ui/meetings/{meetingId}` | One conversation: `summary`, `insight`, `needs`, `handled`, `people`, `sections[].items[]` (questions, promises, signals, facts: `title`, `note`, `meta`, `closed`, `utteranceIds`), `followUp` drafts, `conversation` (the messages). |
| `GET /api/v1/ui/meetings/{meetingId}/transcript` | `lines[]`: `speaker`, `role`, `at`, `text`, `cited`. |
| `GET /api/v1/ui/home?scope=Company` | Home: what matters now, as `sections[]` (`id`, `label`, `ingredients`). |
| `GET /api/v1/ui/home/section?ingredients=unanswered&scope=Company` | One Home section's `items[]`. Ingredients: `unanswered`, `repeated`, `promises`, `problems`, `objections`, `competitors`, `interest`, `needs`, `praise`, `meetings`. |
| `GET /api/v1/ui/home/trends` | The company's charts: `charts[]` (`id`, `label`, `better` up/down, `days[]` of `{ matching, meetings }`, 60 days, today first). |
| `GET /api/v1/ui/home/trends/{chartId}/items?from=0&to=6` | What made a chart: the items behind it for days `from`–`to` back (0 = today, up to 59). |
| `GET /api/v1/ui/trend?days=30` | Conversations per day: `points[]` (`label`, `value`), `total`, `week`, `weekBefore`, `people[]`. |
| `GET /api/v1/ui/tags` | Topics: `ungrouped[]` / `tiles[]` (`name`, `mentions`, `meetings`, `change`, `sentiment`). Filters: `from`, `to`, `type`, `tag`. |

**Show a chart in your product:** call `GET /ui/home/trends`, draw each chart's `days[]`
(`matching` per day; `better` says whether up is good), and on click call
`/ui/home/trends/{id}/items` for the conversations behind it.

**Show results next to a conversation:** after `GET /api/v1/conversations/{id}` says
`processed`, call `GET /ui/meetings/{meetingId}` and show `summary` plus the open items
(`sections[].items[]` without `closed`).

Not available to keys: asking questions in plain words (Ask), creating charts, changing anything.
