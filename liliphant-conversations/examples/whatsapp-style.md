# Example: a WhatsApp-style chat with no "closed" moment

## What the product has (messages arrive one by one)

```json
{ "wa_id": "919812345678", "profile": { "name": "Neha" },
  "message": { "id": "wamid.HBg1", "timestamp": "1764310000", "type": "audio",
               "audio": { "id": "media_551", "mime_type": "audio/ogg; codecs=opus" } } }
```
```json
{ "statuses": [{ "id": "wamid.HBg0", "status": "read", "timestamp": "1764310005" }] }
```

## What Liliphant gets, for each new message

Status updates are left out. The media id is turned into a signed https link that works for an
hour. There is no closed moment, so every send is `new_only` + `open`; Liliphant reads the chat
once it has been quiet for 30 minutes.

```json
{
  "conversationId": "wa-919812345678-15550001111",
  "kind": "chat",
  "send": "new_only",
  "status": "open",
  "people": [
    { "id": "wa:919812345678", "name": "Neha", "phone": "+919812345678", "side": "theirs" },
    { "id": "agent_12", "name": "Ravi Kumar", "email": "ravi@yourco.com", "side": "ours" }
  ],
  "messages": [
    { "id": "wamid.HBg1", "from": "wa:919812345678", "at": "2025-11-28T06:06:40.000Z",
      "attachments": [{ "type": "voice", "url": "https://media.yourco.com/signed/media_551.ogg?exp=…", "mimeType": "audio/ogg" }] }
  ]
}
```
(The agent is listed so later messages from them are valid; listing people who did not write in
this send is fine.)
