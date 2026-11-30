# List User Mentions (`GET /users/me/mentions`)

Returns messages across conversations where the authenticated user was `@mentioned`, ordered newest-first (`message_id DESC`).

---

## Route Overview

- **Method**: `GET`
- **Path**: `/users/me/mentions`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience must include `"chat"`)
- **Rate Limit**: 60 requests per minute per authenticated user
- **Service**: `chat-service` (Port: `4003`)

---

## Request

### Query Parameters
| Parameter | Type | Required | Default | Constraints | Description |
|---|---|---|---|---|---|
| `limit` | `number` | No | `20` | `1–50` | Maximum number of mention items to return |
| `before` | `string` | No | — | ISO-8601 timestamp or TimeUUID | Cursor for paginating older mentions |

---

## Filtering & Ordering

- Queries the ScyllaDB `mentions_by_user` lookup table partitioned by `mentioned_user_id` (`CLUSTERING ORDER BY (message_id DESC)`).
- Excludes deleted messages (`deleted = true`).
- Excludes conversations the user is no longer a member of (e.g., removed from a group after being mentioned).
- Excludes messages from blocked senders (mutual block check via `core-backend` / Redis block cache).
- Enriches `sender` (`userId`, `username`, `name`, `avatarUrl`, `verified`) and `conversationPreview` (`kind`, `name`, `peerName`, `avatarUrl`).

---

## Response (`200 OK`)

```json
{
  "data": [
    {
      "conversationId": "e2f7b8a0-1234-5678-9abc-def012345678",
      "messageId": "04ecb580-ecdf-11f1-8ad2-7665e13571d2",
      "body": "Hey @alice check this out",
      "senderId": "22222222-2222-4222-8222-222222222222",
      "sender": {
        "userId": "22222222-2222-4222-8222-222222222222",
        "username": "bob_dev",
        "name": "Bob",
        "avatarUrl": null,
        "verified": false
      },
      "conversationPreview": {
        "kind": "group",
        "name": "Design Team",
        "peerName": null,
        "avatarUrl": null
      },
      "createdAt": "2026-11-30T16:30:00.000Z"
    }
  ],
  "hasMore": false
}
```

---

## Curl Example

```bash
curl -s "http://localhost:4003/users/me/mentions?limit=20" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```
