# Delete Scheduled Report (`DELETE /analytics/me/reports/schedules/:id`)

Deletes a scheduled analytics email report owned by the authenticated user.

---

## Route Overview

- **Method**: `DELETE`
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

### Path Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | `string` | Yes | Schedule ID (24-character hex ObjectId) |

### Body Parameters
None.

---

## Response

### 204 No Content
Schedule deleted successfully.

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | Schedule ID is not a valid ObjectId |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `403` | `forbidden` | Caller does not own the schedule |
| `403` | `private_account_no_analytics` | Account has `isPrivate: true` |
| `403` | `creator_studio_disabled` | Account has `enableCreatorStudio: false` |
| `404` | `not_found` | Schedule does not exist |

---

## Curl Example

```bash
curl -i -X DELETE http://localhost:4002/analytics/me/reports/schedules/674c31009a1b2c3d4e5f6901 \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response: `HTTP/1.1 204 No Content`.

---

## Related Endpoints

- [List Scheduled Reports](./reports-list.md)
- [Create Scheduled Report](./reports-create.md)
