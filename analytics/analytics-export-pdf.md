# Export Creator Analytics PDF (`GET /analytics/me/export/pdf`)

Generates and streams a printable PDF summary report of the authenticated creator's analytics for the selected period (`7d`, `30d`, `90d`, or custom `from`/`to` range).

---

## Route Overview

- **Method**: `GET`
- **Path**: `/analytics/me/export/pdf`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience must include `"core"`)
- **Rate Limit**: 3 requests per 24 hours per user
- **Service**: `core-api` (Port: `4002`)

---

## Request

### Headers
| Header | Value | Required | Description |
|---|---|---|---|
| `Authorization` | `Bearer <ACCESS_TOKEN>` | Yes | Valid RS256 JWT access token issued by `auth-service` |

### Query Parameters
| Parameter | Type | Required | Constraints | Description |
|---|---|---|---|---|
| `period` | `string` | No | `"7d" \| "30d" \| "90d"` (default `"30d"`) | Reporting window |
| `from` | `string` | No | ISO date (`YYYY-MM-DD`) | Custom range start |
| `to` | `string` | No | ISO date (`YYYY-MM-DD`) | Custom range end |

---

## Response

### 200 OK
Binary PDF document (`Content-Type: application/pdf` with `Content-Disposition: attachment; filename="nebron-analytics-report-30d.pdf"`).

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | Invalid `period` or date range |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `403` | `private_account_no_analytics` | Account has `isPrivate: true` |
| `403` | `creator_studio_disabled` | Account has `enableCreatorStudio: false` |
| `429` | `rate_limit_exceeded` | Exceeded 3 PDF exports per 24 hours |

---

## Curl Example

```bash
curl -i "http://localhost:4002/analytics/me/export/pdf?period=30d" \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  -o nebron-report.pdf
```

Expected response headers: `Content-Type: application/pdf`.

---

## Related Endpoints

- [Export Creator Analytics CSV](./analytics-export-csv.md)
- [Get Creator Analytics Overview](./analytics-overview.md)
