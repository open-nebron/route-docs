# Bot REST API (`bot-gateway`)

Authenticated REST routes for bots acting inside channels and Spaces.

- **Service**: `bot-gateway` (Port `4009`)
- **Authentication**: `Authorization: Bot <bot_token>`
- **Rate Limiting**: Token bucket (`50 req/sec` per bot). Every authenticated response includes:
  - `X-RateLimit-Limit`
  - `X-RateLimit-Remaining`
  - `X-RateLimit-Reset`
  - Exceeding capacity returns `429 Too Many Requests` with `Retry-After`.
- **Permissions & E2E Guard**: Evaluated via `@nebron/permissions` BigInt bitfield and Space channel permissions. Missing permissions or targeting an E2E-encrypted channel returns `403 Forbidden`.

---

## 1. Send Channel Message (`POST /channels/:id/messages`)

- **Required Permission**: `SEND_MESSAGES`

### Request Body
```json
{
  "content": "Hello from bot!",
  "embeds": [
    {
      "title": "Status",
      "description": "All systems operational",
      "color": "#22c55e"
    }
  ],
  "components": [
    {
      "type": 1,
      "components": [
        { "type": 2, "customId": "ack", "label": "Acknowledge", "style": "Primary" }
      ]
    }
  ]
}
```
- `content`: Optional `string` (max `4000`, default `""`)
- `embeds`: Optional `object[]` (max `10`)
- `components`: Optional `object[]` (max `10`)
- Must contain at least one of non-empty `content`, `embeds`, or `components` (`400 empty_message` otherwise).

### Response (`201 Created`)
Returns `{ "data": <message> }`.

---

## 2. Edit Channel Message (`PATCH /channels/:id/messages/:msgId`)

- **Required Permission**: `SEND_MESSAGES` (and bot must own the target message)

### Request Body
Optional `content` (`<=4000`), `embeds` (`<=10`), `components` (`<=10`).

### Response (`200 OK`)
Returns `{ "data": <updatedMessage> }`.

---

## 3. Delete Channel Message (`DELETE /channels/:id/messages/:msgId`)

- **Required Permission**: `MANAGE_MESSAGES`

### Response
`204 No Content`.

---

## 4. Assign Role to Space Member (`PUT /spaces/:id/members/:userId/roles/:roleId`)

- **Required Permission**: `MANAGE_ROLES`

Bridges to `PUT /internal/spaces/:id/members/:userId/roles/:roleId` on `spaces-service`.

### Response (`200 OK`)
Returns `{ "member": ... }`.

---

## 5. Trigger Typing Indicator (`POST /channels/:id/typing`)

- **Required Permission**: `SEND_MESSAGES`

Bridges to `POST /internal/bot/channels/:id/typing` on `chat-service`.

### Response
`204 No Content`.
