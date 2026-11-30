# Reject Verification Request (`POST /admin/verification-requests/:id/reject`)

Rejects a `pending` verification request with a mandatory reason (`10`–`500` characters), triggering a 30-day reapplication cooldown, emitting `core.verification.rejected`, and sending a best-effort email notification.

---

## Route Overview

- **Method**: `POST`
- **Path**: `/admin/verification-requests/:id/reject`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience `"core"`, `admin` role required)
- **Rate Limit**: Default Fastify threshold
- **Service**: `core-api` (Port: `4002`)

---

## Request

### Headers
| Header | Value | Required | Description |
|---|---|---|---|
| `Authorization` | `Bearer <ACCESS_TOKEN>` | Yes | Admin RS256 JWT access token issued by `auth-service` |
| `Content-Type` | `application/json` | Yes | JSON request body |

### Path Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | `string` | Yes | Verification request ID (24-character hex ObjectId) |

### Body Parameters
| Parameter | Type | Required | Constraints | Description |
|---|---|---|---|---|
| `reason` | `string` | Yes | `10`–`500` characters | Reason shown to the applicant |

### Example Request Body
```json
{
  "reason": "Insufficient public proof of brand ownership provided in the application."
}
```

---

## Response

### 204 No Content
Verification request marked `rejected`.

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `invalid_id` | Request ID is not a valid ObjectId |
| `400` | `validation_error` | `reason` is shorter than 10 chars or exceeds 500 chars |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `403` | `forbidden` | Caller does not hold admin privileges |
| `404` | `not_found` | Verification request does not exist |
| `409` | `not_pending` | Verification request is already approved or rejected |

---

## Curl Example

```bash
curl -i -X POST http://localhost:4002/admin/verification-requests/674d10009a1b2c3d4e5f7001/reject \
  -H "Authorization: Bearer <ADMIN_ACCESS_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"reason":"Insufficient public proof of brand ownership provided."}'
```

Expected response: `HTTP/1.1 204 No Content`.

---

## Related Endpoints

- [Approve Verification Request](./verification-request-approve.md)
- [List Verification Requests](./verification-requests-list.md)
