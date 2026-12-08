# Bots Management, Commands, Webhooks, Team & Analytics

Management endpoints exposed by `bot-gateway` (Port `4009`). User-facing management routes require JWT authentication (`Authorization: Bearer <access_token>`). Public read routes require no auth, and `/gateway/*` write helpers accept `Authorization: Bot <token>`.

---

## 1. Create Bot (`POST /bots`) — JWT Required

### Request Body
```json
{
  "name": "SupportBot",
  "description": "Automated support assistant",
  "avatarUrl": "https://cdn.example.com/bot.png",
  "flags": 13
}
```
- `name`: `string` (`1–80` chars)
- `description`: Optional `string` (max `400`)
- `avatarUrl`: Optional URL string or `null`
- `flags`: Intent bitfield integer (`>= 0`, default `0`)

Returns `201 Created` with the created bot record and plaintext initial credentials (`botToken`, `clientSecret`, stored hashed in MongoDB `nebron_bots.bots`).

---

## 2. List Owned / Managed Bots (`GET /bots`) — JWT Required

Returns `{ "bots": [...] }` for bots where the user is `ownerId` or in the management team.

---

## 3. Get Public Bot Profile (`GET /bots/:id`) — Public

Returns `{ "bot": { ..., "isBot": true } }` public profile metadata (excludes hashes/secrets).

---

## 4. Get Full Manageable Bot (`GET /bots/:id/manage`) — JWT Required

Authorized for bot owner or team members. Returns full management view including webhook config and team roster.

---

## 5. Update Bot (`PATCH /bots/:id`) — JWT Required

Updates optional `name`, `description`, `avatarUrl`, and `flags` (intents). Returns `{ "bot": ... }`.

---

## 6. Regenerate Bot Token (`POST /bots/:id/token/regenerate`) — JWT Required

Generates a new bot token, overwrites `tokenHash` (SHA-256) in MongoDB, and returns the new plaintext token **once**.

---

## 7. Install Bot (`POST /bots/:id/install`) — JWT Required

Installs a bot into a Space or User DM.

### Request Body
```json
{
  "targetId": "space-or-user-id",
  "targetType": "space",
  "permissions": "2048"
}
```
- When `targetType === "space"`, bridges via `POST /internal/spaces/:id/bots` on `spaces-service`.
- Returns `201 Created`:
```json
{
  "install": { "...": "..." },
  "spaceEncryptionEnabled": false
}
```

---

## 8. Slash Commands (`PUT /bots/:id/commands`, `GET /bots/:id/commands`, `DELETE /bots/:id/commands/:name`, `PUT /gateway/commands`)

- `GET /bots/:id/commands` (Public): Lists registered slash commands (`{ "commands": [...] }`).
- `PUT /bots/:id/commands` (JWT Required) & `PUT /gateway/commands` (Bot Token Required): Upserts a command.
- `DELETE /bots/:id/commands/:name` (JWT Required): Deletes command by name (`204 No Content`).

### Command Payload
```json
{
  "name": "ping",
  "description": "Check bot latency",
  "defaultMemberPermissions": "0",
  "options": [
    {
      "name": "verbose",
      "description": "Include timing breakdown",
      "type": "boolean",
      "required": false
    }
  ]
}
```
- `name`: `1–32` chars
- `description`: `1–100` chars
- `options`: Max `5` items; `type` in `"string" | "integer" | "boolean" | "user" | "channel"`

---

## 9. Webhooks (`PUT /bots/:id/webhook`, `PUT /gateway/webhook`)

Registers or clears an offline webhook fallback URL.
- `PUT /bots/:id/webhook`: JWT Required
- `PUT /gateway/webhook`: `Authorization: Bot <token>`

### Request Body
```json
{
  "url": "https://bot.example.com/events",
  "secret": "webhook-signing-secret"
}
```
- `url`: Valid URL or `null` to disable webhook fallback.
- `secret`: Optional `8–128` chars or `null`.

---

## 10. Team Management (`POST /bots/:id/team`, `DELETE /bots/:id/team/:memberId`) — JWT Required

- `POST /bots/:id/team`: Add manager via `{ "userId": "..." }` or `{ "username": "@alice" }` (resolved via `CORE_URL/users/username/:username`).
- `DELETE /bots/:id/team/:memberId`: Remove manager from bot team.

---

## 11. Analytics (`GET /bots/:id/analytics`) — JWT Required

### Response (`200 OK`)
```json
{
  "botId": "67...",
  "messageCount": 142,
  "apiCalls": 518,
  "isOnline": true,
  "activeConnections": 1,
  "wsUptimeSeconds": 3600
}
```
