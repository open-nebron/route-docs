# Create Scheduled Report (`POST /analytics/me/reports/schedules`)

Creates a recurring weekly or monthly analytics email report schedule (maximum 3 active schedules per user).

---

## Route Overview

- **Method**: `POST`
- **Path**: `/analytics/me/reports/schedules`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience must include `"core"`)
- **Rate Limit**: Default Fastify threshold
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
| `scheduleType` | `string` | Yes | `"weekly" \| "monthly"` | Delivery cadence |
| `dayOfWeek` | `string` | Conditional | `"mon" \| "tue" \| "wed" \| "thu" \| "fri" \| "sat" \| "sun"` | Required when `scheduleType === "weekly"` |
| `dayOfMonth` | `integer` | Conditional | `1`–`28` | Required when `scheduleType === "monthly"` |
| `timeOfDay` | `string` | Yes | `HH:00` (24-hour format) | Delivery hour |
| `timezone` | `string` | Yes | Valid IANA timezone (max 80 chars) | Schedule evaluation timezone |
| `email` | `string` | Yes | Valid email address | Recipient email |
| `active` | `boolean` | No | Default `true` | Whether schedule is enabled |

### Example Request Body
```json
{
  "scheduleType": "weekly",
  "dayOfWeek": "mon",
  "timeOfDay": "09:00",
  "timezone": "Asia/Kolkata",
  "email": "alex@nebron.com",
  "active": true
}
```

---

## Response

### 201 Created
Schedule created and returned.

```json
{
  "id": "674c31009a1b2c3d4e5f6901",
  "userId": "6b0ba73a722686b4a2cff69f",
  "scheduleType": "weekly",
  "dayOfWeek": "mon",
  "dayOfMonth": null,
  "timeOfDay": "09:00",
  "timezone": "Asia/Kolkata",
  "email": "alex@nebron.com",
  "active": true,
  "lastSentAt": null,
  "lastReportSummary": null,
  "createdAt": "2026-11-30T14:00:00.000Z",
  "updatedAt": "2026-11-30T14:00:00.000Z"
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | Missing `dayOfWeek`/`dayOfMonth`, invalid `HH:00`, invalid timezone, or invalid email |
| `400` | `schedule_limit_reached` | User already has 3 active schedules |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `403` | `private_account_no_analytics` | Account has `isPrivate: true` |
| `403` | `creator_studio_disabled` | Account has `enableCreatorStudio: false` |

---

## Curl Example

```bash
curl -i -X POST http://localhost:4002/analytics/me/reports/schedules \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"scheduleType":"weekly","dayOfWeek":"mon","timeOfDay":"09:00","timezone":"UTC","email":"alex@nebron.com"}'
```

Expected response snippet:
```json
{"id":"674c31009a1b2c3d4e5f6901","scheduleType":"weekly","dayOfWeek":"mon","active":true}
```

---

## Related Endpoints

- [List Scheduled Reports](./reports-list.md)
- [Update Scheduled Report](./reports-update.md)
- [Delete Scheduled Report](./reports-delete.md)
