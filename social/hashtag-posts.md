# List Posts by Hashtag (`GET /hashtags/:tag/posts`)

Returns non-deleted posts matching a hashtag, sorted by `createdAt` descending, filtered for blocked and banned authors.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/hashtags/:tag/posts`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience must include `"core"`)
- **Rate Limit**: Default Fastify threshold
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
| `tag` | `string` | Yes | Hashtag name (leading `#` optional, normalized to lowercase) |

### Query Parameters
| Parameter | Type | Required | Constraints | Description |
|---|---|---|---|---|
| `limit` | `integer` | No | `1`–`50` (default `20`) | Maximum number of posts to return |
| `before` | `string` | No | ISO 8601 `date-time` | Cursor timestamp for older posts |
| `tab` | `string` | No | `"recent" \| "top" \| "media"` (default `"recent"`) | Sort or filter mode (`top` ranks by engagement, `media` returns image posts only) |

---

## Response

### 200 OK
Matching posts and pagination cursor.

```json
{
  "tag": "photography",
  "items": [
    {
      "id": "674c1a009a1b2c3d4e5f6780",
      "authorId": "6b0ba73a722686b4a2cff69f",
      "body": "Golden hour #photography",
      "likeCount": 42,
      "commentCount": 5,
      "createdAt": "2026-11-30T12:00:00.000Z"
    }
  ],
  "nextCursor": null
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | Empty `tag` or invalid `limit`/`before` query parameter |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |

---

## Curl Example

```bash
curl -i "http://localhost:4002/hashtags/photography/posts?limit=20" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"tag":"photography","items":[{"id":"674c1a009a1b2c3d4e5f6780","body":"Golden hour #photography"}],"nextCursor":null}
```

---

## Related Endpoints

- [Get Trending Hashtags](./hashtag-trending.md)
- [Get Hashtag Performance](../analytics/analytics-hashtags.md)

---

## Privacy Visibility

- Excludes posts authored by private accounts unless the viewer follows the author (or is an admin). See [privacy-model.md](./privacy-model.md).
