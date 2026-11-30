# List Saved Reels (`GET /users/me/saved/reels`)

Returns the authenticated user's bookmarked reels sorted by `savedAt` descending, excluding deleted reels and blocked/banned authors.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/users/me/saved/reels`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience must include `"core"`)
- **Rate Limit**: Default Fastify threshold
- **Service**: `core-api` (Port: `4002`)

---

## Request

### Headers
| Header | Value | Required | Description |
|---|---|---|---|
| `Authorization` | `Bearer <ACCESS_TOKEN>` | Yes | Valid RS256 JWT access token issued by `auth-service` |

### Query Parameters
| Parameter | Type | Required | Constraints | Description |
|---|---|---|---|---|
| `limit` | `integer` | No | `1`–`50` (default `20`) | Maximum number of saved reels to return |
| `before` | `string` | No | ISO 8601 `date-time` | Cursor timestamp for older saves |

---

## Response

### 200 OK
Paginated list of saved reels.

```json
{
  "items": [
    {
      "id": "674c1b009a1b2c3d4e5f6781",
      "authorId": "6b0ba73a722686b4a2cff69f",
      "caption": "Quick editing workflow",
      "videoUrl": "https://media.nebron.com/reels/sample.mp4",
      "likeCount": 120,
      "savedByMe": true,
      "savedAt": "2026-11-30T14:21:00.000Z",
      "createdAt": "2026-11-28T12:00:00.000Z"
    }
  ],
  "nextCursor": null
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | `limit` or `before` query parameter is invalid |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |

---

## Curl Example

```bash
curl -i "http://localhost:4002/users/me/saved/reels?limit=20" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"items":[{"id":"674c1b009a1b2c3d4e5f6781","savedByMe":true}],"nextCursor":null}
```

---

## Related Endpoints

- [Save Reel](./reel-save.md)
- [List Saved Posts](./saved-posts-list.md)
