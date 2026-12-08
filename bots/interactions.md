# Bot Interactions, Slash Commands, Modals & Ephemeral Replies

Interaction lifecycle endpoints exposed by `bot-gateway` (Port `4009`).

---

## 1. List Channel Slash Commands (`GET /channels/:id/commands`)

- **Authentication**: Required (`Authorization: Bearer <access_token>`)
- Resolves conversation metadata via `GET /internal/conversations/:id` on `chat-service`.
- For unencrypted Space channels/threads or DM/user installs, merges installed bots' registered slash commands.
- **E2E Rule**: If `encryptionLocked` is true (or conversation not found), returns `{ "commands": [] }`.

### Response (`200 OK`)
```json
{
  "commands": [
    {
      "id": "...",
      "botId": "67...",
      "botName": "SupportBot",
      "botAvatarUrl": null,
      "name": "ticket",
      "description": "Open a support ticket",
      "options": []
    }
  ]
}
```

---

## 2. Create / Dispatch Interaction (`POST /bot-gateway/interactions`, `POST /interactions`)

- **Authentication**: Required (`Authorization: Bearer <access_token>`)
- Routes user button clicks, select menu selections, slash command invocations, or modal submissions to the target bot (`INTERACTION_CREATE`) and mints a one-time interaction callback `token`.

### Request Body
```json
{
  "type": "button",
  "botId": "67...",
  "conversationId": "uuid",
  "spaceId": "space-id-or-null",
  "messageId": "msg-uuid",
  "customId": "confirm_btn",
  "values": [],
  "commandName": "ticket",
  "options": {},
  "fields": {},
  "parentInteractionId": "optional-parent-id"
}
```
- `type`: `"button" | "select" | "command" | "modal_submit"` (also accepts numeric codes `2 | 3 | 5`)

### Response (`201 Created`)
```json
{
  "interactionId": "...",
  "token": "<one-time-interaction-token>",
  "dispatched": true
}
```

---

## 3. Interaction Reply & Modal Trigger

Two equivalent endpoints let bots fulfill a pending interaction:
- `POST /interactions/:id/:token/callback` — authenticated with the interaction's single-use `:token`
- `POST /interactions/:id/reply` — authenticated with `Authorization: Bot <token>`

### Callback Body (Message Reply — Public or Ephemeral)
```json
{
  "type": "message",
  "content": "Only you can see this!",
  "ephemeral": true,
  "embeds": [],
  "components": []
}
```
- When `ephemeral: true`, `chat-service` (`POST /internal/bot/channels/:conversationId/messages`) pushes the message **only** to `ws:user:{targetUserId}` without persisting it to the shared channel history.

### Callback Body (Trigger Modal — `MODAL_SUBMIT`)
```json
{
  "type": "modal",
  "title": "Submit Feedback",
  "customId": "feedback_modal",
  "fields": [
    { "customId": "details", "label": "Details", "style": "paragraph", "required": true }
  ]
}
```
- Also accepts `type: 4` (message) or `type: 9` (modal), and either top-level fields or nested `data: { ... }`.
- Modal triggers invoke `POST /internal/bot/modals` on `chat-service`, delivering `bot.modal.open` exclusively to `ws:user:{targetUserId}`.
