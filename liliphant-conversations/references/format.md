# The conversation format, in full

`POST /api/v1/conversations` with a Send key in `x-api-key`. Body is JSON, at most 2 MB.
`POST /api/v1/conversations/check` takes the same body, runs the same checks, and saves nothing.

Every object refuses fields it does not know. A mistake answers `400 VALIDATION_FAILED` with
`error.details`: a list of `{ path, message }`, one per wrong field, for example
`{ "path": "messages.3.from", "message": "\"ghost\" is not one of the people" }`. The shape is
checked first; the cross-checks (repeated ids, unknown senders, empty messages) come once the
shape is right, so fix and check again until it answers 200.

## Top level

| Field | Required | Rule |
|---|---|---|
| `conversationId` | yes | 1–128 characters. This product's own, stable id. Ids are per company. The same id again adds to the same conversation. |
| `kind` | yes | `chat` or `email`. An email thread is `email`, even when shown inside a chat tool. |
| `send` | yes | `complete`: this is the whole conversation and replaces what Liliphant had. `new_only`: only messages not sent before; they are added, and a message id sent before with different text counts as an edit. |
| `status` | yes | `closed`: read it now. `open`: still going; read once nothing new arrives for 30 min (chat) or 2 h (email). Each new send moves that time on. Sending again with `closed` and nothing new reads it at once. |
| `history` | no | `true` only in the one-time import of past conversations. See history-import.md. Must be `closed`, last message within 30 days. |
| `title` | no | Up to 500 characters. Liliphant also writes its own. |
| `people` | yes | 1–200 people. |
| `messages` | yes | 1–5,000 messages, any order. |

## people[]

| Field | Rule |
|---|---|
| `id` | Required, 1–128 characters, unique in the list. This product's id for the person, **the same in every conversation**. Messages name it in `from`. |
| `side` | Required. `ours` (the company's agents, reps, bots) or `theirs` (the customer). |
| `name` | Required for `ours`. Optional for `theirs`: left out, the customer is called "Visitor". Never send an empty string or a placeholder the product made up; leave it out. |
| `email` | Required for `ours` humans. Optional for `theirs` and for bots. Must be a valid address when present. Never invent one, never send a placeholder like `unknown@…`. |
| `bot` | Optional. `true` for a bot that writes for the company: `side` must be `ours`, `name` required, no email needed. A bot never counts as the conversation's host. |
| `company`, `phone`, `role` | Optional text. |

A customer with no email: Liliphant remembers them by `id`. When a later conversation sends the
same `id` with an email (and name), the earlier conversations are linked to it, and later ones
without it get it filled in. So the `id` MUST be the product's user/contact id, not a number
that restarts in each conversation. Nobody without an email is ever mailed.

## messages[]

| Field | Rule |
|---|---|
| `id` | Required, unique in the conversation, stable (the same message keeps its id in every send). |
| `from` | Required. One of `people[].id`. |
| `at` | Required. ISO 8601 date-time with a time zone: `2026-11-27T10:02:00Z` or `2026-11-27T15:32:00+05:30`. Unix times, local times without a zone, and dates alone are refused. |
| `text` | Up to 20,000 characters. Plain text. A message needs text or at least one attachment. |
| `replyTo` | Optional. The message id this one answers (threads, email replies). |
| `attachments` | Optional, up to 20. |

## attachments[]

| Field | Rule |
|---|---|
| `type` | `voice` (a voice note or call recording), `file` (PDF, Word .docx, text, Markdown, CSV, JSON, HTML), or `image`. |
| `url` | `https` only, public or signed, not on a private network. Must work for 24 hours. Links are compared without their query string, so re-signing on every send is fine. Nothing is downloaded at send time or by `/check`; a bad link shows up later as "could not be read". |
| `name`, `mimeType` | Optional. A name helps the reader. |

Liliphant downloads each link once. Voice notes become their words; files become their text
(up to 20,000 characters); images are kept and shown, not read yet. A file over 5 MB, or past
the first 15 MB of files in one send, is skipped and shown as "too big to read"; that is
expected, so do not filter files yourself. A link that cannot be downloaded is skipped and
reported to the Liliphant team; the conversation is read without it.

## Replies

| Status | `data.state` | Meaning |
|---|---|---|
| 202 | `queued` | Kept; reading has started. |
| 202 | `preparing` | Kept; voice notes and files are being read first. |
| 202 | `open` | Kept; read after `readAfter` unless something new arrives. |
| 202 | `waiting` | Kept; processing is stopped for the company (`note` says why). |
| 200 | `unchanged` | Nothing new. Nothing to do, nothing spent. |
| 400 | — | `VALIDATION_FAILED`, see `error.details`. A converter bug: do not retry. |
| 401 | — | `API_KEY_MISSING` / `API_KEY_INVALID`. |
| 403 | — | `API_KEY_SCOPE`: the key cannot send. |
| 413 | — | `PAYLOAD_TOO_LARGE`: over 2 MB. Send in parts (`complete` first, then `new_only`). |
| 429 | — | `API_KEY_RATE_LIMITED`: wait `Retry-After` seconds. Live sends: 120 a minute per key. History sends: 30 a minute, counted apart. |
| 5xx | — | Retry with backoff. Repeating a send is always safe. |

Every 2xx reply carries `conversationId`, `meetingId` (Liliphant's id, used by the read APIs),
`version`, `messages`, `added` and `lane` (`live` or `history`).

`POST /api/v1/conversations/check` answers 200 `{ "data": { ok, saved: false, conversationId,
kind, status, wouldBe, messages, added, people, customersWithoutEmail, attachments } }`, where
`wouldBe` is `new`, `changed` or `unchanged`, or the same 400 as a real send.

`GET /api/v1/conversations/{conversationId}` (any key) answers the same fields with `state`:
`open`, `pending`, `preparing`, `waiting`, `processing`, `processed`, `skipped` (too little to
read) or `failed`; 404 `CONVERSATION_NOT_FOUND` for an unknown id.

## Re-sends and reading cost

When a send only adds messages after the ones already read, Liliphant reads only the new ones
(with the messages just before them and the summary so far), keeps what it found earlier, and
closes earlier questions and promises the new messages settle. Editing or removing earlier
messages makes it read the whole conversation again. So: keep message ids and texts stable, and
prefer `new_only` (or `complete` with the same earlier messages) over rewriting history.
