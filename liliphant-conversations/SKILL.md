---
name: liliphant-conversations
description: Connect this product's chats, support conversations or email threads to Liliphant, so Liliphant reads each one like a meeting (summary, questions, promises, signals) and shows results through its API. Use when asked to "send our chats to Liliphant", "connect Intercom/Zendesk/Freshdesk/our inbox/our chat service to Liliphant", write the Liliphant converter, import the last 30 days of conversations into Liliphant, or show Liliphant results inside this product.
---

# Send conversations to Liliphant

You are writing a small converter inside THIS codebase. It turns this product's conversations
into the one format Liliphant accepts, sends each one, and (if asked) reads results back.
Liliphant does everything after that: reading voice notes and files, the AI reading, the screens.

The whole API on one page, for reference: https://github.com/Walkover-Web-Solution/liliphant-skill/blob/main/API.md

Liliphant is strict on purpose. It refuses any field it does not know and names the exact field
that is wrong. Your converter takes only what Liliphant needs from this product's data and
drops everything else. Never pass this product's objects through as they are.

Work in this order. Do not skip step 1.

## 1. Find, then ask

**First, look.** Search the codebase (and any service it calls) before asking anything. Find:

- where conversations, messages and people live: tables, models, an API, another service;
- what ends a conversation: a "closed", "resolved" or "solved" status, event or webhook;
- where names and emails of customers and agents come from;
- how files and voice notes are stored, and how to get a link to one;
- what each message's sender can be: customer, agent, bot, system, private note.

If the data is spread over several services (messages in one, users in another, files in a
third), read [references/microservices.md](references/microservices.md) now.

**Then ask the developer, in ONE message,** only what you could not find. Show what you found.
These two always need the developer's answer, even when the code seems to say:

1. **Which side is each kind of sender on?** `ours` (the company's own agents, reps, bots) or
   `theirs` (the customer). Liliphant reads the two sides very differently.
2. **Does a conversation have a "closed" moment here?** If yes, which status or event. If not,
   say so: that is fine (see step 5).

Ask these too, unless the code already answered them:

3. Where do customer emails come from? A chat visitor often has none; that is allowed (step 3).
4. Can the code make a link to each file or voice note that works for 24 hours?
5. Should Liliphant's results be shown in this product too? Which: the conversation's summary
   and open items, its transcript, Home's sections, the company's charts, or topics?
6. Should the last 30 days of past conversations be imported once? (Step 6.)

Wait for the answers. Do not guess the two must-ask ones.

## 2. Keys and settings

- The developer makes keys in Liliphant: **Settings → API keys → Create key**. A key that can
  **Send** is for the converter. A key that can **Read** is only for step 7.
- Keep keys in server-side settings, for example `LILIPHANT_API_KEY` (and `LILIPHANT_READ_KEY`).
  Never put a key in front-end code, a mobile app, a URL, a log or the repository.
- Base URL in a setting too, `LILIPHANT_API_URL`, default `https://meet-analyzer-api.50agents.com`.
- Every call sends the key in the `x-api-key` header.
- First call, to check the key works: `GET /api/v1/key`. It answers with the company name and
  what the key can do.

## 3. The format

`POST /api/v1/conversations`, JSON. The full rules, every error and edge case are in
[references/format.md](references/format.md); the JSON Schema is
[schema/conversation.schema.json](schema/conversation.schema.json). The short version:

```json
{
  "conversationId": "intercom-88213",
  "kind": "chat",
  "send": "complete",
  "status": "closed",
  "title": "Invoice shows wrong plan",
  "people": [
    { "id": "user_5512", "name": "Asha Rao", "email": "asha@client.com", "side": "theirs", "company": "Client Ltd" },
    { "id": "visitor_91f2", "side": "theirs" },
    { "id": "agent_7", "name": "Ravi Kumar", "email": "ravi@yourco.com", "side": "ours", "role": "Support agent" }
  ],
  "messages": [
    { "id": "m1", "from": "user_5512", "at": "2026-11-27T10:00:00Z", "text": "My invoice shows the Pro plan but we are on Basic." },
    { "id": "m2", "from": "agent_7", "at": "2026-11-27T10:04:00+05:30", "text": "I will send a corrected invoice by Friday.",
      "attachments": [{ "type": "file", "url": "https://files.yourco.com/signed/abc", "name": "invoice.pdf" }] }
  ]
}
```

- `conversationId`: this product's own id, stable. The same id again adds to the same conversation.
- `kind`: `chat` or `email`.
- `send`: `complete` (the whole conversation) or `new_only` (only messages not sent before).
- `status`: `closed` (read it now) or `open` (still going; Liliphant reads it once it goes quiet).
- `people[].id`: this product's own id for that person, the SAME in every conversation. For a
  customer it must be their user id here, never a per-conversation number. A product with no
  user ids (a mailbox): use the lowercased email address.
- **Our people** (`ours`) need `name` and `email`. A person with an email but no display name:
  use the part of the address before the @. **A bot** that writes to customers for the company is `ours` with
  `"bot": true`, a `name`, and no email.
- **A customer** (`theirs`) may leave out `email` and `name` when this product does not know
  them (Liliphant calls them "Visitor" and links them up once an email appears in a later
  conversation). Leave out placeholder names the product made up ("Visitor 51877", "Guest").
- **Never invent an email**, for anyone. Not for a bot, not for a customer, not a "no-reply@".
- `people` may list people who wrote nothing in this send, and must list everyone who did.
- `messages[].at`: ISO date-time WITH a time zone. Never local time without one.
- `attachments`: `voice`, `file` or `image`, each an `https` link Liliphant can download.
  Send every file the message has; Liliphant skips files over 5 MB itself.
- **Links must work for 24 hours** (Liliphant may download them up to a few hours after the
  send: an open chat is read only once it goes quiet, an import goes through a slower lane).
  A freshly signed link on every send is fine: links are compared without their query string.

## 4. Write the converter

- One **pure function** from this product's conversation (and its people) to the format above.
- Put the side rules from step 1 in one place, with a comment that the developer chose them.
- **Which messages to send** (fixed rules, do not ask about each one):
  - send messages written by a customer, an agent, or a bot that really answers (`ours`, `bot: true`);
  - leave out system events (assigned, tagged, closed, rated, "X joined"), delivery receipts
    (sent, delivered, read), private or internal notes between agents, auto-replies that only
    acknowledge ("We got your message", greetings, out-of-office), automatic notifications nobody
    typed (template reminders, invoices from a no-reply sender), and empty messages with no text
    and no file;
  - a message that replies to one you left out: drop its `replyTo`;
  - a message whose text is HTML: turn it into plain text (keep line breaks and links);
  - an email: send the new part of each email; drop quoted earlier emails and long signatures
    when the product separates them, otherwise send the body as it is.
- **Times stored without a zone** (for example "2026-11-24 15:40:12" plus a workspace time
  zone setting): convert them with that zone. Unix times: seconds or milliseconds, check which.
- Write a unit test with a real-looking conversation from this codebase (bot message, private
  note, system event, file, a customer with no email). Assert the sides, what was left out,
  and that every `at` has a time zone. Use the test runner the repo already has; if none is
  installed, the language's built-in one (`node --test`, Python `unittest`).
- Platform-specific traps (Intercom parts, Zendesk comments, Freshdesk, Crisp, Front, WhatsApp,
  raw email): [references/platforms.md](references/platforms.md).

## 5. Send

- **When:**
  - The product has a "closed" moment: send `complete` + `status: closed` on it. If it reopens,
    send nothing while it is open again (Liliphant keeps showing the earlier closed version); on
    the next close send `complete` + `closed` again. Liliphant reads only what was added since.
    Auto-close after a quiet day counts as closed. A conversation that closes long after it
    started is still sent live; the 30-day limit is only for the import.
  - No "closed" moment: send new messages as they come, `new_only` + `status: open` (the first
    send too), or batch them every few minutes. Liliphant reads the conversation once nothing new
    has arrived for 30 minutes (chat) or 2 hours (email).
  - Tracking what was sent for `new_only`: keep the id or time of the last message sent per
    conversation. If that is hard, send `complete` every time instead; it costs no more.
- Send from a background job or a queue, never inside a customer's request. Repeating a send is
  always safe: an unchanged conversation answers `200 unchanged` and costs nothing.
- **While developing, use `POST /api/v1/conversations/check`.** Same body, same checks, nothing
  saved, nothing spent. It says `wouldBe` new / changed / unchanged.
- The answers and what to do (details in [references/format.md](references/format.md)):
  - `202` `queued`, `preparing` or `open`: done. `200` `unchanged`: nothing to do.
  - `400 VALIDATION_FAILED`: a converter bug. Log `error.details` (each wrong field by path, for
    example `messages.3.from`). Do not retry.
  - `401` / `403`: wrong, turned-off or read-only key. Do not retry.
  - `413`: over 2 MB. Send the first part `complete`, then the rest in `new_only` sends.
  - `429`: wait the `Retry-After` seconds, then retry.
  - `5xx` or network error: retry with backoff (1, 5, 30 minutes).
- `GET /api/v1/conversations/{conversationId}` says where one is (`open`, `pending`,
  `preparing`, `processing`, `processed`, `skipped`, `failed`, `waiting`) and its `meetingId`.
- In a one-off script, shorten the retry waits (seconds, not minutes).

## 6. Import the last 30 days (only if the developer said yes)

A one-time script, reusing the same converter, that sends past conversations with
`"history": true`. Read [references/history-import.md](references/history-import.md) first: it
must send only conversations whose last message is within 30 days, only closed ones, slowly
(it has its own limit of 30 a minute), and it can be stopped and run again safely.

## 7. Show results (only if asked)

Use the **Read** key, from this product's server. Endpoints and what they return, including
the company's charts and topics and how to show them: [references/read-results.md](references/read-results.md).
A Read key sees the whole company, so show results only to people who should see them. Keys
cannot ask questions in plain words (Ask), create charts, or change anything in Liliphant.

## 8. Before you finish

1. Run the converter's unit test.
2. Call `GET /api/v1/key` with the real key.
3. `/check` does not download files. Open one real file link from outside this network (a
   phone on mobile data, or a laptop off VPN) to make sure Liliphant will be able to reach it.
4. Run `POST /api/v1/conversations/check` on 3 real conversations of different shapes (one with
   a file, one with a bot, one with a customer without email). Fix every 400 until all pass.
5. Send ONE real conversation through the real path (closed, or open for a product with no
   closed moment). Show the developer the reply and `GET /api/v1/conversations/{id}`.
6. Tell the developer, in plain words:
   - the settings to add (`LILIPHANT_API_KEY`, `LILIPHANT_API_URL`, and `LILIPHANT_READ_KEY` if used);
   - which event or job sends conversations, and whether it sends `closed` or `open`;
   - the side rules they chose and the messages that are left out;
   - how to run the 30-day import, if built.
