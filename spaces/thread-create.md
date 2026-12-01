# Create Message Thread (`POST /conversations/:id/messages/:messageId/thread`)

Creates a Discord-style thread conversation linked to a parent message in a space channel (idempotent: returns `200 OK` with the existing thread if one already exists).

- **Method**: `POST`
- **Path**: `/conversations/:id/messages/:messageId/thread`
- **Service**: `chat-service` (`4003`)
- **Authentication**: `Bearer <accessToken>` (`chat` audience)
- **Permissions**: Space member with `VIEW_CHANNEL` and `SEND_MESSAGES`. Disabled on `announcement` channels (`403 threads_disabled`).

## Request Body (optional JSON)
| Field | Type | Required | Description |
|---|---|---|---|
| `title` | `string` | No | Optional thread title (`1–100` chars) |
| `autoArchiveMinutes` | `number` | No | Inactivity timeout in minutes (`60–43200`, default `10080` = 7 days) |

## Response (`201 Created` / `200 OK` if existing)
```json
{
  "thread": {
    "threadConversationId": "uuid",
    "parentConversationId": "uuid",
    "parentMessageId": "timeuuid",
    "createdBy": "userId",
    "author": { "userId": "...", "username": "...", "name": "...", "avatarUrl": null, "verified": false },
    "createdAt": "ISO-8601",
    "lastMessageAt": "ISO-8601",
    "archivedAt": null,
    "autoArchiveMinutes": 10080,
    "messageCount": 0,
    "participantIds": ["userId"],
    "participants": [],
    "title": "Discussion",
    "tags": []
  }
}
```
- **Errors**: `403 threads_disabled`, `403 missing_permission`, `404 conversation_not_found`, `404 message_not_found`
