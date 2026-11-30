# Follow User (`POST /users/:userId/follow`)

Follows another user (idempotent), increments follower/following counts, records the attribution source in `follow_sources` via the optional `X-Follow-Source` header, and emits `core.user.followed`.

---

## Route Overview

- **Method**: `POST`
- **Path**: `/users/:userId/follow`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience must include `"core"`)
- **Rate Limit**: Default Fastify threshold
- **Service**: `core-api` (Port: `4002`)

---

## Request

### Headers
| Header | Value | Required | Description |
|---|---|---|---|
| `Authorization` | `Bearer <ACCESS_TOKEN>` | Yes | Valid RS256 JWT access token issued by `auth-service` |
| `X-Follow-Source` | `profile \| feed \| reel \| search \| suggestion \| other` | No | Optional attribution source for creator follower analytics; invalid or omitted values normalize to `other` |

### Path Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `userId` | `string` | Yes | Target user ID to follow |

### Body Parameters
None.

---

## Response

### 204 No Content
User followed (or already following).

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `self_action_not_allowed` | Caller attempts to follow themselves |
| `400` | `validation_error` | `userId` is empty or invalid |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `403` | `blocked` | A block exists between caller and target user |
| `404` | `not_found` | Target user profile does not exist |

---

## Curl Example

```bash
curl -i -X POST http://localhost:4002/users/6b0ba73a722686b4a2cff6a0/follow \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  -H "X-Follow-Source: profile"
```

Expected response: `HTTP/1.1 204 No Content`.

---

## Related Endpoints

- [Get Audience Sources](../analytics/analytics-audience-sources.md)
- [Explore Suggestions](./explore-suggestions.md)
- [Get User Public Stats](./user-stats-public.md)
