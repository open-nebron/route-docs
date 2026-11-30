# Get Hashtag Summary (`GET /hashtags/:tag`)

Returns public metadata for a hashtag including non-deleted post count, follower count, `followedByViewer` state, and `banned` moderation status. Authentication is optional.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/hashtags/:tag`
- **Authentication**: Optional (`Bearer <accessToken>`, audience `"core"` if provided)
- **Rate Limit**: 120 requests per minute per IP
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
| `tag` | `string` | Yes | Hashtag name (`1`–`50` lowercase `[a-z0-9_]`) |

### Body Parameters
None.

---

## Response

### 200 OK
Hashtag metadata summary (returns `banned: true` with `reason` and `message` if restricted).

```json
{
  "tag": "photography",
  "postCount": 148,
  "followerCount": 32,
  "followedByViewer": true,
  "banned": false
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `invalid_tag` | Tag fails `^[a-z0-9_]{1,50}$` validation |
| `429` | `rate_limit_exceeded` | Exceeded 120 reads per minute per IP |

---

## Curl Example

```bash
curl -i http://localhost:4002/hashtags/photography
```

Expected response snippet:
```json
{"tag":"photography","postCount":148,"followerCount":32,"followedByViewer":false,"banned":false}
```

---

## Related Endpoints

- [Follow Hashtag](./hashtag-follow.md)
- [List Posts by Hashtag](./hashtag-posts.md)
