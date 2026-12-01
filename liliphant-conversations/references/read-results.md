# Reading results back (Read key)

Full reference for every route and field: the **Liliphant API docs**
(https://app.docstar.io/p/getting-started?collectionId=aD50r9xq3Sz7) and the one-page guide
https://github.com/Walkover-Web-Solution/liliphant-skill/blob/main/API.md.

`GET /api/v1/conversations/{conversationId}` (any key) says where one conversation is and gives
its `meetingId`, which the routes below use.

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
