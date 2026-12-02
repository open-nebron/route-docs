# Space Audit Log (`GET /spaces/:id/audit-log`)

Retrieves governance, moderation, role, channel, invite, emoji, and settings audit entries retained for 90 days (MongoDB TTL index).

---

## Route Overview
- **Method**: `GET`
- **Path**: `/spaces/:id/audit-log?limit=50&before=&actorId=&action=`
- **Authentication**: `Bearer <accessToken>` (`spaces` audience)
- **Permissions**: Requires `MANAGE_SPACE`.

### Query Parameters
| Parameter | Type | Default | Description |
|---|---|---|---|
| `limit` | `number` | `50` | Page size (`1..100`) |
| `before` | `string` | — | Cursor (`ObjectId`) |
| `actorId` | `string` | — | Filter by actor user ID |
| `action` | `string` | — | Filter by action (`member_kicked`, `member_role_added`, `role_created`, `channel_created`, etc.) |

### Response (`200 OK`)
```json
{
  "data": [
    {
      "id": "674d1c000000000000000001",
      "actor": {
        "userId": "admin-id",
        "username": "alice",
        "name": "Alice",
        "avatarUrl": null,
        "verified": true
      },
      "action": "member_kicked",
      "target": "member",
      "targetId": "user-id",
      "metadata": { "targetName": "Bob" },
      "createdAt": "2026-12-02T05:15:00.000Z"
    }
  ],
  "hasMore": false,
  "nextCursor": null
}
```
