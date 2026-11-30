# Admin Moderation Analytics (`GET /admin/analytics/moderation`)

Returns report volume, resolution/dismissal/pending counts, average resolution time, report breakdowns by type/reason, moderator actions, top moderators, and resolution-time histogram.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/admin/analytics/moderation`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience `"core"`, `admin` role required)
- **Rate Limit**: 120 requests per minute per admin user
- **Service**: `core-api` (Port: `4002`)

---

## Request

### Headers
| Header | Value | Required | Description |
|---|---|---|---|
| `Authorization` | `Bearer <ACCESS_TOKEN>` | Yes | Admin RS256 JWT access token issued by `auth-service` |

### Query Parameters
| Parameter | Type | Required | Constraints | Description |
|---|---|---|---|---|
| `period` | `string` | No | `"7d" \| "30d" \| "90d"` (default `"30d"`) | Reporting window |
| `from` | `string` | No | ISO date (`YYYY-MM-DD`) | Custom range start |
| `to` | `string` | No | ISO date (`YYYY-MM-DD`) | Custom range end |

---

## Response

### 200 OK
Moderation workload and resolution metrics.

```json
{
  "period": "30d",
  "reports": {
    "created": 19,
    "resolved": 14,
    "dismissed": 2,
    "pending": 3,
    "avgResolutionTimeHours": 3.4
  },
  "byType": { "post": 10, "comment": 5, "user": 4 },
  "byReason": { "spam": 9, "harassment": 6, "other": 4 },
  "actions": { "ban": 2, "delete_content": 8, "warn": 4 },
  "topAdmins": [
    { "adminId": "6b0ba73a722686b4a2cff69f", "username": "admin", "actionsTaken": 12 }
  ],
  "resolutionTimeHistogram": [
    { "bucket": "<1h", "count": 6 },
    { "bucket": "1-6h", "count": 7 }
  ]
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | Invalid `period` or date range |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `403` | `forbidden` | Caller does not hold admin privileges |
| `429` | `rate_limit_exceeded` | Exceeded 120 requests per minute |

---

## Curl Example

```bash
curl -i "http://localhost:4002/admin/analytics/moderation?period=30d" \
  -H "Authorization: Bearer <ADMIN_ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"period":"30d","reports":{"created":19,"resolved":14,"pending":3}}
```

---

## Related Endpoints

- [Admin Analytics Overview](./admin-analytics-overview.md)
- [Admin Bulk Export](../analytics/admin-export-bulk.md)
