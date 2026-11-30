# Admin Bulk Export (`POST /admin/analytics/export/bulk`)

Generates a bulk CSV export for a selected platform dataset (`users`, `content`, or `moderation`) over the requested period. Strictly rate limited to 2 exports per 24 hours per admin.

---

## Route Overview

- **Method**: `POST`
- **Path**: `/admin/analytics/export/bulk`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience `"core"`, `admin` role required)
- **Rate Limit**: 2 requests per 24 hours per admin user
- **Service**: `core-api` (Port: `4002`)

---

## Request

### Headers
| Header | Value | Required | Description |
|---|---|---|---|
| `Authorization` | `Bearer <ACCESS_TOKEN>` | Yes | Admin RS256 JWT access token issued by `auth-service` |
| `Content-Type` | `application/json` | Yes | JSON request body |

### Body Parameters
| Parameter | Type | Required | Constraints | Description |
|---|---|---|---|---|
| `type` | `string` | Yes | `"users" \| "content" \| "moderation"` | Target dataset to export |
| `period` | `string` | No | `"7d" \| "30d" \| "90d"` (default `"30d"`) | Reporting window |
| `from` | `string` | No | ISO date (`YYYY-MM-DD`) | Custom range start |
| `to` | `string` | No | ISO date (`YYYY-MM-DD`) | Custom range end |
| `format` | `string` | No | `"csv"` (default `"csv"`) | Output format |

### Example Request Body
```json
{
  "type": "users",
  "period": "30d",
  "format": "csv"
}
```

---

## Response

### 200 OK
`Content-Type: text/csv; charset=utf-8` with `Content-Disposition: attachment; filename="nebron-bulk-users-30d.csv"`.

```csv
userId,username,createdAt,postCount,followerCount,isBanned,isVerified
6b0ba73a722686b4a2cff69f,alex.smith,2026-11-16T22:30:00.000Z,12,52,false,false
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | Invalid `type`, `period`, or `format` |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `403` | `forbidden` | Caller does not hold admin privileges |
| `429` | `rate_limit_exceeded` | Exceeded 2 bulk exports per 24 hours |

---

## Curl Example

```bash
curl -i -X POST http://localhost:4002/admin/analytics/export/bulk \
  -H "Authorization: Bearer <ADMIN_ACCESS_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"type":"users","period":"30d","format":"csv"}' \
  -o bulk-users.csv
```

Expected response headers: `Content-Type: text/csv; charset=utf-8`.

---

## Related Endpoints

- [Admin Export Platform CSV](./admin-export-csv.md)
- [Admin Users Analytics](../admin/admin-analytics-users.md)
