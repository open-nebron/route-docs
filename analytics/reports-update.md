# Update Scheduled Report (`PUT /analytics/me/reports/schedules/:id`)

Updates cadence, delivery time, timezone, recipient email, or `active` status of an existing scheduled analytics report owned by the caller.

---

## Route Overview

- **Method**: `PUT`
- **Path**: `/analytics/me/reports/schedules/:id`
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

### Path Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | `string` | Yes | Schedule ID (24-character hex ObjectId) |

### Body Parameters
| Parameter | Type | Required | Constraints | Description |
|---|---|---|---|---|
| `scheduleType` | `string` | No | `"weekly" \| "monthly"` | Delivery cadence |
| `dayOfWeek` | `string` | No | `"mon" \| "tue" \| "wed" \| "thu" \| "fri" \| "sat" \| "sun"` | Day of week |
| `dayOfMonth` | `integer` | No | `1`–`28` | Day of month |
| `timeOfDay` | `string` | No | `HH:00` (24-hour format) | Delivery hour |
| `timezone` | `string` | No | Valid IANA timezone (max 80 chars) | Timezone |
| `email` | `string` | No | Valid email address | Recipient email |
| `active` | `boolean` | No | — | Enable or pause schedule |

### Example Request Body
```json
{
  "timeOfDay": "10:00",
  "active": false
}
```

---

## Response

### 200 OK
Updated schedule object.

```json
{
  "id": "674c31009a1b2c3d4e5f6901",
  "userId": "6b0ba73a722686b4a2cff69f",
  "scheduleType": "weekly",
  "dayOfWeek": "mon",
  "dayOfMonth": null,
  "timeOfDay": "10:00",
  "timezone": "UTC",
  "email": "alex@nebron.com",
  "active": false,
  "lastSentAt": null,
  "lastReportSummary": null,
  "createdAt": "2026-11-30T14:00:00.000Z",
  "updatedAt": "2026-11-30T14:15:00.000Z"
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | Invalid schedule ID or field format |
| `400` | `schedule_limit_reached` | Re-activating exceeds 3 active schedules |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `403` | `forbidden` | Caller does not own the schedule |
| `403` | `private_account_no_analytics` | Account has `isPrivate: true` |
| `403` | `creator_studio_disabled` | Account has `enableCreatorStudio: false` |
| `404` | `not_found` | Schedule does not exist |

---

## Curl Example

```bash
curl -i -X PUT http://localhost:4002/analytics/me/reports/schedules/674c31009a1b2c3d4e5f6901 \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"timeOfDay":"10:00","active":false}'
```

Expected response snippet:
```json
{"id":"674c31009a1b2c3d4e5f6901","timeOfDay":"10:00","active":false}
```

---

## Related Endpoints

- [List Scheduled Reports](./reports-list.md)
- [Create Scheduled Report](./reports-create.md)
- [Delete Scheduled Report](./reports-delete.md)
