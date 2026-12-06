# List Scheduled Reports (`GET /analytics/me/reports/schedules`)

Lists all recurring weekly or monthly analytics email report schedules configured by the authenticated user.

---

## Route Overview

- **Method**: `GET`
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

### Body Parameters
None.

---

## Response

### 200 OK
Object containing `schedules` array of configured schedules.

```json
{
  "schedules": [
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
  ]
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `403` | `private_account_no_analytics` | Account has `isPrivate: true` |
| `403` | `creator_studio_disabled` | Account has `enableCreatorStudio: false` |

---

## Curl Example

```bash
curl -i http://localhost:4002/analytics/me/reports/schedules \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"schedules":[{"id":"674c31009a1b2c3d4e5f6901","scheduleType":"weekly","dayOfWeek":"mon","active":true}]}
```

---

## Related Endpoints

- [Create Scheduled Report](./reports-create.md)
- [Update Scheduled Report](./reports-update.md)
- [Delete Scheduled Report](./reports-delete.md)
