# Unfollow Hashtag (`DELETE /hashtags/:tag/follow`)

Unfollows a hashtag for the authenticated user (idempotent) and emits `core.hashtag.unfollowed` if a follow record existed.

---

## Route Overview

- **Method**: `DELETE`
- **Path**: `/hashtags/:tag/follow`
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
| `tag` | `string` | Yes | Hashtag name (`1`–`50` lowercase `[a-z0-9_]`) |

### Body Parameters
None.

---

## Response

### 204 No Content
Hashtag unfollowed (idempotent).

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `invalid_tag` | Tag fails `^[a-z0-9_]{1,50}$` validation |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |

---

## Curl Example

```bash
curl -i -X DELETE http://localhost:4002/hashtags/photography/follow \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response: `HTTP/1.1 204 No Content`.

---

## Related Endpoints

- [Follow Hashtag](./hashtag-follow.md)
- [List Followed Hashtags](./hashtag-followed-list.md)
