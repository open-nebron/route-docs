# Remove Comment Reaction (`DELETE /comments/:id/reactions/:emoji`)

Removes the caller's emoji reaction from a comment (idempotent no-op if absent), emits `core.comment.reaction.removed`, and returns the updated reaction summary.

---

## Route Overview

- **Method**: `DELETE`
- **Path**: `/comments/:id/reactions/:emoji`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience must include `"core"`)
- **Rate Limit**: 60 requests per minute per user
- **Service**: `core-api` (Port: `4002`)

---

## Request

### Headers
| Header | Value | Required | Description |
|---|---|---|---|
| `Authorization` | `Bearer <ACCESS_TOKEN>` | Yes | Valid RS256 JWT access token issued by `auth-service` |

### Path Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | `string` | Yes | Comment ID (24-character hex ObjectId) |
| `emoji` | `string` | Yes | URL-encoded emoji to remove |

### Body Parameters
None.

---

## Response

### 200 OK
Reaction removed and updated summary returned.

```json
{
  "reactions": [
    {
      "emoji": "❤️",
      "count": 1,
      "userIds": ["6b0ba73a722686b4a2cff6a0"]
    }
  ]
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `invalid_id` | Comment ID is not a valid ObjectId |
| `400` | `invalid_emoji` | Emoji parameter fails validation |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `404` | `not_found` | Comment does not exist |
| `429` | `rate_limit_exceeded` | Exceeded 60 reaction writes per minute |

---

## Curl Example

```bash
curl -i -X DELETE "http://localhost:4002/comments/674c1f2e9a1b2c3d4e5f6789/reactions/%F0%9F%94%A5" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"reactions":[]}
```

---

## Related Endpoints

- [Add Comment Reaction](./comment-reactions-put.md)
- [Get Comment Reactions](./comment-reactions-get.md)
