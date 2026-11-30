# List Verification Requests (`GET /admin/verification-requests`)

Lists account verification requests for administrators sorted by `createdAt` descending, enriched with requester profile summaries.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/admin/verification-requests`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience `"core"`, `admin` role required)
- **Rate Limit**: Default Fastify threshold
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
| `status` | `string` | No | `"pending" \| "approved" \| "rejected" \| "all"` (default `"pending"`) | Filter by request status |
| `limit` | `integer` | No | `1`–`100` (default `30`) | Page size |
| `before` | `string` | No | ISO 8601 `date-time` | Pagination cursor |
| `category` | `string` | No | `"creator" \| "brand" \| "public_figure" \| "journalist" \| "government" \| "other"` | Filter by category |

---

## Response

### 200 OK
Paginated list of verification requests enriched with requester profiles.

```json
{
  "data": [
    {
      "id": "674d10009a1b2c3d4e5f7001",
      "userId": "6b0ba73a722686b4a2cff69f",
      "category": "creator",
      "reason": "Independent photographer and educator publishing weekly visual essays...",
      "documentUrl": "https://example.com/portfolio",
      "status": "pending",
      "reviewedBy": null,
      "reviewedAt": null,
      "rejectionReason": null,
      "createdAt": "2026-11-30T15:10:00.000Z",
      "user": {
        "userId": "6b0ba73a722686b4a2cff69f",
        "username": "alex.smith",
        "name": "Alex Smith",
        "avatarUrl": null,
        "verified": false,
        "followerCount": 145,
        "createdAt": "2026-11-16T22:30:00.000Z"
      }
    }
  ],
  "hasMore": false
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | Invalid `status`, `category`, or `limit` |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `403` | `forbidden` | Caller does not hold admin privileges |

---

## Curl Example

```bash
curl -i "http://localhost:4002/admin/verification-requests?status=pending&limit=30" \
  -H "Authorization: Bearer <ADMIN_ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"data":[{"id":"674d10009a1b2c3d4e5f7001","category":"creator","status":"pending"}],"hasMore":false}
```

---

## Related Endpoints

- [Get Verification Request Detail](./verification-request-detail.md)
- [Approve Verification Request](./verification-request-approve.md)
- [Reject Verification Request](./verification-request-reject.md)
