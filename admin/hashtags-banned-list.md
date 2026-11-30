# List Banned Hashtags (`GET /admin/hashtags/banned`)

Lists all currently banned hashtags sorted by `bannedAt` descending, including live `affectedContentCount` across non-deleted posts and comments.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/admin/hashtags/banned`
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
| `limit` | `integer` | No | `1`–`100` (default `30`) | Page size |
| `before` | `string` | No | ISO 8601 `date-time` | Pagination cursor |

---

## Response

### 200 OK
Paginated list of banned hashtags.

```json
{
  "data": [
    {
      "tag": "spam",
      "reason": "Coordinated spam and phishing links using this hashtag.",
      "bannedBy": "6b0ba73a722686b4a2cff69f",
      "bannedAt": "2026-11-30T16:00:00.000Z",
      "affectedContentCount": 4
    }
  ],
  "hasMore": false
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | `limit` outside `1`–`100` |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `403` | `forbidden` | Caller does not hold admin privileges |

---

## Curl Example

```bash
curl -i "http://localhost:4002/admin/hashtags/banned?limit=30" \
  -H "Authorization: Bearer <ADMIN_ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"data":[{"tag":"spam","affectedContentCount":4}],"hasMore":false}
```

---

## Related Endpoints

- [Ban Hashtag](./hashtag-ban.md)
- [Unban Hashtag](./hashtag-unban.md)
- [List Moderation Queue](./moderation-queue-list.md)
