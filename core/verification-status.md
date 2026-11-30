# Get Verification Status (`GET /verification/status`)

Returns the authenticated user's verification badge state, any active pending application, and the most recent rejection with its 30-day reapply timestamp (`canRetryAt`).

---

## Route Overview

- **Method**: `GET`
- **Path**: `/verification/status`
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

### 200 OK
Current verification status.

```json
{
  "verified": false,
  "category": null,
  "verifiedAt": null,
  "pendingRequest": {
    "id": "674d10009a1b2c3d4e5f7001",
    "category": "creator",
    "createdAt": "2026-11-30T15:10:00.000Z"
  },
  "lastRejection": null
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `404` | `profile_not_found` | User profile does not exist |

---

## Curl Example

```bash
curl -i http://localhost:4002/verification/status \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"verified":false,"category":null,"verifiedAt":null,"pendingRequest":null,"lastRejection":null}
```

---

## Related Endpoints

- [Request Account Verification](./verification-request-create.md)
- [Cancel Verification Request](./verification-request-cancel.md)
