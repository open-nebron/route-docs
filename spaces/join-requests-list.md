# List Space Join Requests (`GET /spaces/:id/join-requests`)

Lists membership requests for a private space, enriched with requester profile summaries (`username`, `name`, `avatarUrl`, `verified`).

---

## Route Overview
- **Method**: `GET`
- **Path**: `/spaces/:id/join-requests?status=pending&limit=30&before=`
- **Authentication**: `Bearer <accessToken>` (`spaces` audience)
- **Permissions**: Requires `MANAGE_SPACE`.

### Query Parameters
| Parameter | Type | Default | Description |
|---|---|---|---|
| `status` | `"pending" \| "accepted" \| "rejected"` | `"pending"` | Filter by request status |
| `limit` | `number` | `30` | Max entries (`1..50`) |
| `before` | `string` | — | Request ObjectId cursor for pagination |

### Response (`200 OK`)
```json
{
  "data": [
    {
      "id": "674d1b000000000000000009",
      "spaceId": "674d1a000000000000000001",
      "userId": "user-id",
      "user": {
        "userId": "user-id",
        "username": "alice",
        "name": "Alice",
        "avatarUrl": null,
        "verified": true
      },
      "status": "pending",
      "createdAt": "2026-12-02T05:00:00.000Z",
      "reviewedAt": null,
      "reviewedBy": null,
      "rejectionReason": null
    }
  ],
  "hasMore": false,
  "nextCursor": null
}
```
