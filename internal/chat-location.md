# Internal Chat Location Endpoints (`POST /internal/conversations/:conversationId/*`)

Internal service-to-service routes exposed by `chat-service` for `core-backend` location sharing verification and message insertion.

---

## Route Overview

- **Authentication**: Internal service token header (`x-internal-token` or `Authorization: Bearer <INTERNAL_TOKEN>`)
- **Service**: `chat-service` (Port: `4004`)

---

## 1. Check Conversation Membership (`POST /internal/conversations/:conversationId/check-member`)

### Request Body
```json
{ "userId": "uuid" }
```

### Response (`200 OK`)
```json
{ "isMember": true, "canSend": true }
```
Validates DM/group membership in ScyllaDB or Space channel/thread `view` + `send` permissions via `spaces-service`. Returns `{ "isMember": false, "canSend": false }` for non-members or invalid UUIDs.

---

## 2. Insert Location Message (`POST /internal/conversations/:conversationId/location-message`)

### Request Body
```json
{
  "senderId": "uuid",
  "kind": "location_static | location_live",
  "body": "{\"shareId\":\"...\"}"
}
```

### Behavior
1. Enforces send permissions and mutual block filters (`204 No Content` silently on DM mutual block / rejected message request, matching normal message send).
2. Inserts message into `messages` with `kind: "location_static"` or `"location_live"`.
3. Updates conversation preview (`[Location]` or `[Live Location]`) and publishes `message.new` on `ws:conv:{conversationId}`.
4. Returns `201 Created` with `{ "data": formattedMessage }`.
