# Reading results back

Use a **Read** key in `x-api-key`, from this product's server only. Each call answers
`{ "data": … }`. A Read key sees the whole company: show results only to people allowed to see
that customer or conversation. Keys cannot use Ask or change anything in Liliphant.

| Call | What it gives |
|---|---|
| `GET /api/v1/conversations/{conversationId}` | Where one conversation is, and its `meetingId`. |
| `GET /api/v1/ui/meetings?pageSize=20` | The company's conversations and meetings, newest first, with a `nextCursor`. |
| `GET /api/v1/ui/meetings/{meetingId}` | One conversation: title, type, summary, people, sections of items (questions, promises, signals, facts), each with the lines it came from, follow-up drafts. |
| `GET /api/v1/ui/meetings/{meetingId}/transcript` | The lines as Liliphant read them. |
| `GET /api/v1/ui/home?scope=Company` | Home: what matters now across the company. |
| `GET /api/v1/ui/home/trends` | Home's charts. |

Typical use: after `GET /api/v1/conversations/{id}` says `processed`, store its `meetingId`
next to the conversation in this product, then show the summary and open items from
`GET /api/v1/ui/meetings/{meetingId}` on the conversation's page. Cache it; refetch when a new
send was made for that conversation.
