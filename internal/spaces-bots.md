# Internal: Space Bot Install & Role Assignment (`spaces-service`)

Internal endpoints exposed by `spaces-service` (`4005`) for `bot-gateway`.

- **Authentication**: `x-internal-token` header (or `Authorization: Bearer <INTERNAL_TOKEN>`) matching `INTERNAL_TOKEN`

---

## 1. Install Bot in Space (`POST /internal/spaces/:id/bots`)

Records the bot in the Space roster with its granted permission bitfield and returns Space encryption status (`encryptionEnabled`) so `bot-gateway` and the install UI can enforce E2E warnings.

### Request Body
```json
{
  "botId": "67...",
  "name": "SupportBot",
  "avatarUrl": "https://cdn.example.com/bot.png",
  "permissions": "2048",
  "addedBy": "user-uuid"
}
```

### Response (`201 Created`)
Returns `{ "encryptionEnabled": false, ... }`.

---

## 2. Assign Role as Bot (`PUT /internal/spaces/:id/members/:userId/roles/:roleId`)

Assigns `:roleId` to `:userId` inside Space `:id` after `bot-gateway` has verified `PermissionBits.MANAGE_ROLES`.

### Request Body (Optional)
```json
{
  "actorId": "bot-id"
}
```

### Response (`200 OK`)
Returns `{ "member": ... }`.
