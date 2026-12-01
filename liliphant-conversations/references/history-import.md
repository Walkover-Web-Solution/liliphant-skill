# One-time import of the last 30 days

Only when the developer asked for it. A script (or a job run once) that reuses the SAME
converter as live sending.

## Rules Liliphant enforces

- Each conversation is sent with `"history": true` and `"status": "closed"`.
- Its last message must be within the last 30 days. An older one is refused with
  `400`, path `history` ("history covers the last 30 days …"). Do not send those at all.
- History sends have their own limit: **30 a minute per key**, apart from the live 120. A `429`
  says how long to wait in `Retry-After`.
- History conversations are read in a separate, slower lane, so live conversations never wait.
  They send no emails and run no automations.

## How to write it

1. Select conversations that are **closed** and whose **last message** is newer than now minus
   30 days (minus an hour of margin). Count from the last message as a real instant: convert
   local times with their zone first. Order newest first, so the most useful arrive first.
   - A product with no closed moment: take conversations quiet for at least a day.
   - Conversations still open: NOT in the import. The live path sends them (on close, or as
     `open` for a product with no closed moment).
2. For each: build the body with the live converter, set `history: true`, `status: closed`,
   `send: complete`.
3. Send one at a time, about 2 seconds apart. On `429`, wait `Retry-After` and retry the same one.
   On `5xx`, retry with backoff. On `400`, log `error.details` and move on (it is a converter
   bug to fix; the rerun will pick it up).
4. Keep a small checkpoint (the last conversation id done, or a list of done ids) so the script
   can stop and start again. Resending is safe anyway: unchanged conversations answer
   `200 unchanged` and cost nothing.
5. Print a final count: sent, unchanged, refused (with reasons), failed.
6. Offer a `--dry-run` that uses `POST /api/v1/conversations/check` instead of sending.

If a conversation is sent by both the import and the live path, that is fine: the same id is
one conversation, nothing is read twice, and the latest send decides its lane.
