# Admin Export Platform CSV (`GET /admin/analytics/export/csv`)

Exports platform-wide daily metrics as a UTF-8 CSV download for administrators.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/admin/analytics/export/csv`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience `"core"`, `admin` role required)
- **Rate Limit**: 120 requests per minute per admin user (shared admin analytics limiter)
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
`Content-Type: text/csv; charset=utf-8` with `Content-Disposition: attachment; filename="nebron-platform-analytics-30d.csv"`.

```csv
date,newUsers,activeUsers,postsCreated,reelsCreated,storiesCreated,messagesSent,reportsCreated
2026-11-29,14,182,42,11,19,840,2
2026-11-30,19,205,51,14,23,910,1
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
curl -i "http://localhost:4002/admin/analytics/export/csv?period=30d" \
  -H "Authorization: Bearer <ADMIN_ACCESS_TOKEN>" \
  -o platform-analytics.csv
```

Expected response headers: `Content-Type: text/csv; charset=utf-8`.

---

## Related Endpoints

- [Admin Bulk Export](./admin-export-bulk.md)
- [Admin Platform Overview](../admin/admin-analytics-overview.md)
