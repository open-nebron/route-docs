# Internal: Chat Bot Delivery & Metadata Endpoints (`chat-service`)

Internal service-to-service endpoints exposed by `chat-service` (Port `4003`) for `bot-gateway`.

- **Authentication**: `x-internal-token` header (or `Authorization: Bearer <INTERNAL_TOKEN>`) matching `INTERNAL_TOKEN`

---

## 1. Conversation Metadata (`GET /internal/conversations/:conversationId`)

Used by `bot-gateway` to resolve `spaceId`, `kind`, `memberIds`, and `encryptionLocked`.

### Response (`200 OK`)
```json
{
  "conversation": {
    "id": "uuid",
    "kind": "channel",
    "name": "general",
    "spaceId": "space-id-or-null",
    "channelId": "channel-id-or-null",
    "memberIds": ["uuid-1"],
    "encryptionLocked": false
  }
}
```

---

## 2. Send Bot Message or Ephemeral Reply (`POST /internal/bot/channels/:conversationId/messages`)

Inserts a `kind: "bot"` message (with optional `embeds`, `components`, `interactionId`, `isBot: true`) or sends an ephemeral reply directly to `ws:user:{targetUserId}` without persisting to public channel history.
- Enforces E2E rule: returns `403 Forbidden` (`channel_encrypted`) when `conv.encryptionLocked` is true.

### Request Body
```json
{
  "senderId": "bot-id",
  "content": "Hello!",
  "embeds": [],
  "components": [],
  "botName": "SupportBot",
  "botAvatarUrl": null,
  "interactionId": "optional-interaction-id",
  "ephemeral": false,
  "targetUserId": "user-uuid-when-ephemeral"
}
```

### Response (`201 Created`)
Returns `{ "data": <message> }`.

---

## 3. Edit Bot Message (`PATCH /internal/bot/channels/:conversationId/messages/:messageId`)

Edits an existing bot message (`senderId` must match original author) and publishes `message.edited` to `ws:conv:{conversationId}`.

### Request Body
```json
{
  "senderId": "bot-id",
  "content": "Updated content",
  "embeds": [],
  "components": []
}
```

---

## 4. Open Modal Prompt (`POST /internal/bot/modals`)

Publishes a `bot.modal.open` WebSocket frame exclusively to `ws:user:{targetUserId}`.

### Request Body
```json
{
  "targetUserId": "user-uuid",
  "interactionId": "interaction-id",
  "botId": "bot-id",
  "botName": "SupportBot",
  "conversationId": "conv-uuid",
  "customId": "feedback_modal",
  "title": "Feedback",
  "fields": [
    { "customId": "details", "label": "Details", "style": "paragraph", "required": true }
  ]
}
```

### Response (`202 Accepted`)
`{ "queued": true }`.

---

## 5. Bot Typing Indicator (`POST /internal/bot/channels/:conversationId/typing`)

Publishes `{ type: "typing.update", payload: { conversationId, userId: senderId, isBot: true, isTyping: true } }` to `ws:conv:{conversationId}` and returns `204 No Content`.
