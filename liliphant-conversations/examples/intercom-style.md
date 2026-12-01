# Example: an Intercom-style conversation

## What the product has

```json
{
  "id": "88213", "state": "closed", "created_at": 1764237600,
  "source": { "id": "1789001", "author": { "type": "lead", "id": "lead_77", "name": null, "email": null },
              "body": "<p>Hi, is the WhatsApp add-on monthly?</p>" },
  "conversation_parts": [
    { "id": "p1", "part_type": "assignment", "author": { "type": "bot", "id": "bot_1" }, "created_at": 1764237610, "body": null },
    { "id": "p2", "part_type": "comment", "author": { "type": "bot", "id": "bot_1", "name": "Operator" }, "created_at": 1764237612,
      "body": "<p>Thanks! A teammate will reply shortly.</p>" },
    { "id": "p3", "part_type": "note", "author": { "type": "admin", "id": "adm_7", "name": "Ravi Kumar", "email": "ravi@yourco.com" },
      "created_at": 1764237700, "body": "<p>Looks like a pricing lead, loop in sales</p>" },
    { "id": "p4", "part_type": "comment", "author": { "type": "admin", "id": "adm_7", "name": "Ravi Kumar", "email": "ravi@yourco.com" },
      "created_at": 1764237760, "body": "<p>Yes, 2,000 a month. Price sheet attached.</p>",
      "attachments": [{ "name": "prices.pdf", "url": "https://downloads.intercomcdn.com/i/o/123/prices.pdf" }] },
    { "id": "p5", "part_type": "close", "author": { "type": "admin", "id": "adm_7" }, "created_at": 1764237800, "body": null }
  ]
}
```

## What Liliphant gets

The first message keeps the product's own id (`source.id`). The auto-reply is left out (it only acknowledges), so the bot is not in `people`. The private
note, the assignment and the close event are left out. The lead has no email or name, so they
come with their lead id only.

```json
{
  "conversationId": "intercom-88213",
  "kind": "chat",
  "send": "complete",
  "status": "closed",
  "people": [
    { "id": "lead_77", "side": "theirs" },
    { "id": "adm_7", "name": "Ravi Kumar", "email": "ravi@yourco.com", "side": "ours" }
  ],
  "messages": [
    { "id": "1789001", "from": "lead_77", "at": "2025-11-27T10:00:00.000Z", "text": "Hi, is the WhatsApp add-on monthly?" },
    { "id": "p4", "from": "adm_7", "at": "2025-11-27T10:02:40.000Z", "text": "Yes, 2,000 a month. Price sheet attached.",
      "attachments": [{ "type": "file", "url": "https://downloads.intercomcdn.com/i/o/123/prices.pdf", "name": "prices.pdf" }] }
  ]
}
```
