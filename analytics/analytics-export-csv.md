# Export Creator Analytics CSV (`GET /analytics/me/export/csv`)

Exports the authenticated creator's daily analytics (`posts`, `reels`, `stories`, `audience`, or combined) as a UTF-8 CSV download.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/analytics/me/export/csv`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience must include `"core"`)
- **Rate Limit**: 5 requests per 24 hours per user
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
| `types` | `string` | No | Comma-separated content types | Optional filter (e.g. `posts,reels`) |

---

## Response

### 200 OK
`Content-Type: text/csv; charset=utf-8` with `Content-Disposition: attachment; filename="nebron-analytics-30d.csv"`.

```csv
date,impressions,reach,views,likes,comments,shares,saves,followersGained
2026-11-29,240,180,95,21,3,1,4,2
2026-11-30,210,145,80,19,4,1,3,2
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | Invalid `period` or date range |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `403` | `private_account_no_analytics` | Account has `isPrivate: true` |
| `403` | `creator_studio_disabled` | Account has `enableCreatorStudio: false` |
| `429` | `rate_limit_exceeded` | Exceeded 5 CSV exports per 24 hours |

---

## Curl Example

```bash
curl -i "http://localhost:4002/analytics/me/export/csv?period=30d" \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  -o nebron-analytics.csv
```

Expected response headers: `Content-Type: text/csv; charset=utf-8` and `Content-Disposition: attachment; filename="..."`.

---

## Related Endpoints

- [Export Creator Analytics PDF](./analytics-export-pdf.md)
- [Admin Export Platform CSV](./admin-export-csv.md)
