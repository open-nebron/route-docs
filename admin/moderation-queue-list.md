# List Moderation Queue (`GET /admin/moderation/queue`)

Lists hashtag moderation queue entries (`pending`, `approved`, `removed`, or `all`) sorted by `createdAt` descending, enriched with author profile summaries. Also paired with `POST /admin/moderation/queue/:id/approve` and `POST /admin/moderation/queue/:id/remove`.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/admin/moderation/queue`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience `"core"`, `admin` role required)
- **Rate Limit**: Default Fastify threshold
- **Service**: `core-api` (Port: `4002`)

---

## Request

### Headers
| Header | Value | Required | Description |
|---|---|---|---|
| `Authorization` | `Bearer <ACCESS_TOKEN>` | Yes | Admin RS256 JWT access token issued by `auth-service` |

### Query Parameters
| Parameter | Type | Required | Constraints | Description |
|---|---|---|---|---|
| `status` | `string` | No | `"pending" \| "approved" \| "removed" \| "all"` (default `"pending"`) | Filter by queue status |
| `limit` | `integer` | No | `1`–`100` (default `30`) | Page size |
| `before` | `string` | No | ISO 8601 `date-time` | Pagination cursor |
| `type` | `string` | No | `"post" \| "comment" \| "reel"` | Filter by content type |

---

## Response

### 200 OK
Paginated moderation queue entries.

```json
{
  "data": [
    {
      "id": "674d20009a1b2c3d4e5f8001",
      "type": "post",
      "contentId": "674c1a009a1b2c3d4e5f6780",
      "authorId": "6b0ba73a722686b4a2cff69f",
      "reason": "banned_hashtag",
      "metadata": {
        "tag": "spam",
        "contentPreview": "Example post using #spam"
      },
      "status": "pending",
      "reviewedBy": null,
      "reviewedAt": null,
      "createdAt": "2026-11-30T16:00:00.000Z",
      "author": {
        "userId": "6b0ba73a722686b4a2cff69f",
        "username": "alex.smith",
        "name": "Alex Smith",
        "avatarUrl": null,
        "verified": false
      }
    }
  ],
  "hasMore": false
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | Invalid `status`, `type`, or `limit` |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `403` | `forbidden` | Caller does not hold admin privileges |

---

## Curl Example

```bash
curl -i "http://localhost:4002/admin/moderation/queue?status=pending&limit=30" \
  -H "Authorization: Bearer <ADMIN_ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"data":[{"id":"674d20009a1b2c3d4e5f8001","type":"post","reason":"banned_hashtag","status":"pending"}],"hasMore":false}
```

---

## Related Endpoints

- [Ban Hashtag](./hashtag-ban.md)
- [List Banned Hashtags](./hashtags-banned-list.md)
