# Request Account Verification (`POST /verification/request`)

Submits an account verification request for the authenticated user. Rejects already-verified accounts (`400`), duplicate pending requests (`409`), and reapplications within 30 days of a rejection (`429`). Emits `core.verification.requested` and sends a best-effort admin notification email via Resend.

---

## Route Overview

- **Method**: `POST`
- **Path**: `/verification/request`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience must include `"core"`)
- **Rate Limit**: Default Fastify threshold (30-day cooldown enforced after rejection)
- **Service**: `core-api` (Port: `4002`)

---

## Request

### Headers
| Header | Value | Required | Description |
|---|---|---|---|
| `Authorization` | `Bearer <ACCESS_TOKEN>` | Yes | Valid RS256 JWT access token issued by `auth-service` |
| `Content-Type` | `application/json` | Yes | JSON request body |

### Body Parameters
| Parameter | Type | Required | Constraints | Description |
|---|---|---|---|---|
| `category` | `string` | Yes | `"creator" \| "brand" \| "public_figure" \| "journalist" \| "government" \| "other"` | Verification category |
| `reason` | `string` | Yes | `100`–`1000` characters | Justification for account verification |
| `documentUrl` | `string \| null` | No | Valid URL (`<= 2048` chars) | Optional supporting proof URL |

### Example Request Body
```json
{
  "category": "creator",
  "reason": "Independent photographer and educator publishing weekly visual essays and tutorials on Nebron with an established public portfolio.",
  "documentUrl": "https://example.com/portfolio"
}
```

---

## Response

### 201 Created
Verification request created in `pending` state.

```json
{
  "id": "674d10009a1b2c3d4e5f7001",
  "status": "pending",
  "createdAt": "2026-11-30T15:10:00.000Z"
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `already_verified` | Caller's profile is already verified |
| `400` | `validation_error` | Invalid `category`, `reason` outside `100`–`1000` chars, or invalid `documentUrl` |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `409` | `request_pending` | Caller already has an active pending verification request |
| `429` | `cooldown_active` | Caller was rejected within the last 30 days (returns `retryAfterDays`) |

---

## Curl Example

```bash
curl -i -X POST http://localhost:4002/verification/request \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"category":"creator","reason":"Independent photographer and educator publishing weekly visual essays and tutorials on Nebron with an established public portfolio."}'
```

Expected response snippet:
```json
{"id":"674d10009a1b2c3d4e5f7001","status":"pending","createdAt":"2026-11-30T15:10:00.000Z"}
```

---

## Related Endpoints

- [Get Verification Status](./verification-status.md)
- [Cancel Verification Request](./verification-request-cancel.md)
