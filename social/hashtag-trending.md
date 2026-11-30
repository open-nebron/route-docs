# Get Trending Hashtags (`GET /hashtags/trending`)

Returns the most active hashtags over the last 7 days sorted by post count descending.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/hashtags/trending`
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
| `limit` | `integer` | No | `1`–`50` (default `10`) | Maximum number of trending hashtags to return |

---

## Response

### 200 OK
Array of trending hashtags with post counts.

```json
[
  { "tag": "photography", "postCount": 148 },
  { "tag": "typescript", "postCount": 93 },
  { "tag": "nebron", "postCount": 64 }
]
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | `limit` is outside `1`–`50` |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |

---

## Curl Example

```bash
curl -i "http://localhost:4002/hashtags/trending?limit=10" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response snippet:
```json
[{"tag":"photography","postCount":148},{"tag":"typescript","postCount":93}]
```

---

## Related Endpoints

- [List Posts by Hashtag](./hashtag-posts.md)
- [Explore Trending Content](./explore-trending.md)
