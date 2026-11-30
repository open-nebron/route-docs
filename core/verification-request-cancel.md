# Cancel Verification Request (`DELETE /verification/request`)

Cancels the authenticated user's active pending verification request and emits `core.verification.cancelled`.

---

## Route Overview

- **Method**: `DELETE`
- **Path**: `/verification/request`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience must include `"core"`)
- **Rate Limit**: Default Fastify threshold
- **Service**: `core-api` (Port: `4002`)

---

## Request

### Headers
| Header | Value | Required | Description |
|---|---|---|---|
| `Authorization` | `Bearer <ACCESS_TOKEN>` | Yes | Valid RS256 JWT access token issued by `auth-service` |

### Body Parameters
None.

---

## Response

### 204 No Content
Pending verification request cancelled and removed.

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `404` | `not_found` | Caller has no pending verification request |

---

## Curl Example

```bash
curl -i -X DELETE http://localhost:4002/verification/request \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response: `HTTP/1.1 204 No Content`.

---

## Related Endpoints

- [Request Account Verification](./verification-request-create.md)
- [Get Verification Status](./verification-status.md)
