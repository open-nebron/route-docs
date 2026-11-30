# Get Comment Reactions (`GET /comments/:id/reactions`)

Returns the aggregated emoji reaction summary for a comment. Authentication is optional; `userIds` per emoji is capped at 50 entries.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/comments/:id/reactions`
- **Authentication**: Optional (`Bearer <accessToken>`, audience `"core"` if provided)
- **Rate Limit**: 120 requests per minute per user or IP
- **Service**: `core-api` (Port: `4002`)

---

## Request

### Headers
| Header | Value | Required | Description |
|---|---|---|---|
| `Authorization` | `Bearer <ACCESS_TOKEN>` | No | Optional RS256 JWT access token |

### Path Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | `string` | Yes | Comment ID (24-character hex ObjectId) |

### Body Parameters
None.

---

## Response

### 200 OK
Reaction summary for the comment.

```json
{
  "reactions": [
    {
      "emoji": "🔥",
      "count": 3,
      "userIds": ["6b0ba73a722686b4a2cff69f", "6b0ba73a722686b4a2cff6a0"]
    }
  ]
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `invalid_id` | Comment ID is not a valid ObjectId |
| `404` | `not_found` | Comment does not exist |
| `429` | `rate_limit_exceeded` | Exceeded 120 reads per minute |

---

## Curl Example

```bash
curl -i http://localhost:4002/comments/674c1f2e9a1b2c3d4e5f6789/reactions
```

Expected response snippet:
```json
{"reactions":[{"emoji":"🔥","count":3,"userIds":["6b0ba73a722686b4a2cff69f"]}]}
```

---

## Related Endpoints

- [Add Comment Reaction](./comment-reactions-put.md)
- [Remove Comment Reaction](./comment-reactions-delete.md)
