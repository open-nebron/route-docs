# Approve Verification Request (`POST /admin/verification-requests/:id/approve`)

Approves a `pending` verification request, sets `verified: true` and `verificationCategory` on the user's profile, emits `core.user.verified` and `core.profile.updated`, sends a best-effort confirmation email, and returns the updated profile.

---

## Route Overview

- **Method**: `POST`
- **Path**: `/admin/verification-requests/:id/approve`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience `"core"`, `admin` role required)
- **Rate Limit**: Default Fastify threshold
- **Service**: `core-api` (Port: `4002`)

---

## Request

### Headers
| Header | Value | Required | Description |
|---|---|---|---|
| `Authorization` | `Bearer <ACCESS_TOKEN>` | Yes | Admin RS256 JWT access token issued by `auth-service` |

### Path Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | `string` | Yes | Verification request ID (24-character hex ObjectId) |

### Body Parameters
None.

---

## Response

### 200 OK
Updated requester profile with `verified: true`.

```json
{
  "userId": "6b0ba73a722686b4a2cff69f",
  "username": "alex.smith",
  "name": "Alex Smith",
  "verified": true,
  "verifiedAt": "2026-11-30T15:15:00.000Z",
  "verificationCategory": "creator"
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `invalid_id` | Request ID is not a valid ObjectId |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `403` | `forbidden` | Caller does not hold admin privileges |
| `404` | `not_found` | Verification request or requester profile does not exist |
| `409` | `not_pending` | Verification request is already approved or rejected |

---

## Curl Example

```bash
curl -i -X POST http://localhost:4002/admin/verification-requests/674d10009a1b2c3d4e5f7001/approve \
  -H "Authorization: Bearer <ADMIN_ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"userId":"6b0ba73a722686b4a2cff69f","verified":true,"verificationCategory":"creator"}
```

---

## Related Endpoints

- [Reject Verification Request](./verification-request-reject.md)
- [Unverify User](./user-unverify.md)
