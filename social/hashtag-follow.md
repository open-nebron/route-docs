# Follow Hashtag (`POST /hashtags/:tag/follow`)

Follows a hashtag on behalf of the authenticated user (idempotent). Enforces a cap of 100 followed hashtags (`429 too_many_follows`), rejects banned hashtags (`400 hashtag_banned`), and emits `core.hashtag.followed`.

---

## Route Overview

- **Method**: `POST`
- **Path**: `/hashtags/:tag/follow`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience must include `"core"`)
- **Rate Limit**: Default Fastify threshold (cap 100 followed tags per user)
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
| `tag` | `string` | Yes | Hashtag name (`1`–`50` lowercase `[a-z0-9_]` chars; leading `#` stripped) |

### Body Parameters
None.

---

## Response

### 204 No Content
Hashtag followed (or already followed).

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `invalid_tag` | Tag fails `^[a-z0-9_]{1,50}$` validation |
| `400` | `hashtag_banned` | Target hashtag is banned by administrators |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `429` | `too_many_follows` | Caller already follows 100 hashtags |

---

## Curl Example

```bash
curl -i -X POST http://localhost:4002/hashtags/photography/follow \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response: `HTTP/1.1 204 No Content`.

---

## Related Endpoints

- [Unfollow Hashtag](./hashtag-unfollow.md)
- [Get Hashtag Summary](./hashtag-get.md)
- [List Followed Hashtags](./hashtag-followed-list.md)
