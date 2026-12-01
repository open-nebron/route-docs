# Add Comment Reaction (`PUT /comments/:id/reactions/:emoji`)

Adds an emoji reaction from the authenticated user to a comment (idempotent). Validates that the comment is not deleted and the emoji is a valid 1–8 codepoint emoji, emits `core.comment.reaction.added`, and returns the updated reaction summary.

---

## Route Overview

- **Method**: `PUT`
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
| `emoji` | `string` | Yes | URL-encoded emoji (1–8 UTF-8 codepoints, validated against emoji regex) |

### Body Parameters
None.

---

## Response

### 200 OK
Reaction recorded and aggregated reaction summary returned (`userIds` capped at 50 per emoji).

```json
{
  "reactions": [
    {
      "emoji": "🔥",
      "count": 3,
      "userIds": ["6b0ba73a722686b4a2cff69f", "6b0ba73a722686b4a2cff6a0"]
    },
    {
      "emoji": "❤️",
      "count": 1,
      "userIds": ["6b0ba73a722686b4a2cff69f"]
    }
  ]
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `invalid_id` | Comment ID is not a valid ObjectId |
| `400` | `invalid_emoji` | Path parameter is not a valid 1–8 codepoint emoji |
| `400` | `comment_deleted` | Target comment is soft-deleted |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `404` | `not_found` | Comment does not exist |
| `429` | `rate_limit_exceeded` | Exceeded 60 reaction writes per minute |

---

## Curl Example

```bash
curl -i -X PUT "http://localhost:4002/comments/674c1f2e9a1b2c3d4e5f6789/reactions/%F0%9F%94%A5" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"reactions":[{"emoji":"🔥","count":1,"userIds":["6b0ba73a722686b4a2cff69f"]}]}
```

---

## Related Endpoints

- [Remove Comment Reaction](./comment-reactions-delete.md)
- [Get Comment Reactions](./comment-reactions-get.md)

---

## Privacy Visibility

- Returns `403 private_account` (with header `X-Private-Account: 1`) if the parent post/reel author's account is private and the viewer is not a follower (or admin). See [privacy-model.md](./privacy-model.md).
