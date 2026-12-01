# Known traps, by kind of platform

Read the part that matches this product. The rules in SKILL.md step 4 always apply.

## Intercom-style (conversation + parts)

- A conversation has a first message (`source`) plus a list of `conversation_parts`. The first
  message is a message too: do not drop it, and use its own `source.id` as the message id.
- `snoozed` is not closed. A `close` part that carries a body ("Reply & close") is also a message.
- `part_type` tells you what a part is: `comment` (a message), `note` (private, LEAVE OUT),
  `assignment`, `open`, `close`, `snoozed`, `away_mode_assignment` (events, LEAVE OUT).
- `author.type`: `user` / `lead` / `contact` → `theirs`; `admin` / `team` → `ours`; a `bot` that
  answers → `ours` with `bot: true` (a bot that only acknowledges is left out).
  A lead often has no email: send it without one, with its contact id as `id`.
- Bodies are HTML. Convert to text.
- Times are Unix seconds: convert with a time zone (`new Date(s * 1000).toISOString()`).
- "Closed" is a `close` part or `state: closed`; reopened conversations get more parts.

## Zendesk-style (ticket + comments)

- Users come separately (side-loaded `users`, or another call). Map `author_id` to the user to
  get name, email and role (`end-user` → `theirs`, `agent` / `admin` → `ours`).
- `public: false` comments are internal notes: LEAVE OUT.
- Ticket `status` `solved` or `closed` is the closed moment. A solved ticket can reopen.
- Comment `attachments[].content_url` may need auth; ask for a signed or token link that works
  for 24 hours.

## Freshdesk / Front / Help Scout / Crisp

- Same pattern: find the private-note flag (`private`, `is_note`, `type: note`) and drop those.
- Emails sent from the help desk come as conversations of `kind: email` when the customer wrote
  by email, `chat` for chat widgets.

## Own chat service, microservices

- Messages often carry only a sender id; names and emails live in a user or account service.
  Build a lookup once per conversation, not one call per message.
- A `senderType`, `role` or `actor` field usually decides the side. Bots and auto-replies are
  often `system` or `bot`: a bot that talks to the customer is `ours`; system events are left out.
- See microservices.md.

## WhatsApp-style (Business API, BSPs)

- No "closed" moment: send `new_only` + `status: open` as messages arrive (or batch every few
  minutes). Liliphant reads after 30 minutes of quiet.
- The conversation id is usually the customer's number plus your business number; keep it stable.
- Customers have a phone and a profile name, rarely an email: send `phone`, `name`, no email,
  with the WhatsApp id (or your contact id) as `id`.
- Voice notes are audio (ogg/opus): `type: voice`. Media ids must be turned into a downloadable
  https link (most providers give a temporary URL; make sure it lives 24 hours, or re-sign it).
- Status updates (sent, delivered, read) and template notifications sent automatically: LEAVE OUT.
  (A template event often holds only the template name; there is no text worth sending.)

## Raw email (IMAP, Gmail API, MIME)

- `kind: email`. A thread is the conversation: use the thread id (Gmail `threadId`, or the root
  `Message-ID` from `References` / `In-Reply-To`).
- `at` from the `Date` header, which has a zone. `id` from `Message-ID`. `replyTo` from
  `In-Reply-To`, when that message is in the thread.
- People from `From` / `To` / `Cc`: your company's domain(s) → `ours`, others → `theirs`. Ask the
  developer which domains are the company's. Mailing-list or no-reply senders: leave out.
- Text: prefer the text/plain part; otherwise convert text/html. Cut quoted earlier mail from
  the first of: a line "On … wrote:" (it may wrap onto two lines), "-----Original Message-----",
  a "From: … Sent: …" header block, or a run of lines starting with `>`. Cut the signature after a
  line that is exactly "-- ", and "Sent from my iPhone"-style footers and legal disclaimers.
- Out-of-office and other automatic replies (`Auto-Submitted: auto-replied`, `X-Autoreply`,
  "Out of office" subjects) and mail from no-reply senders: leave the message out. If the
  thread's first mail is such a mail, keep the thread from the first real message.
- Attachments: upload or serve them so Liliphant gets an https link; inline images can be left out.
- No "closed" moment usually: `status: open`, and Liliphant reads after 2 hours of quiet.
