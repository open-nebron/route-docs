# Get Creator Posts Analytics (`GET /analytics/me/posts`)

Returns per-post performance metrics for posts authored by the caller, sorted by `createdAt` descending.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/analytics/me/posts`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience must include `"core"`)
- **Rate Limit**: Default Fastify threshold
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
| `limit` | `integer` | No | `1`–`50` (default `20`) | Page size |
| `before` | `string` | No | ISO 8601 `date-time` | Pagination cursor |

---

## Response

### 200 OK
Paginated post analytics rows.

```json
{
  "items": [
    {
      "postId": "674c1a009a1b2c3d4e5f6780",
      "preview": "Golden hour #photography",
      "thumbnailUrl": "https://media.nebron.com/posts/thumb.jpg",
      "createdAt": "2026-11-29T18:10:00.000Z",
      "impressions": 640,
      "reach": 480,
      "likes": 42,
      "comments": 5,
      "shares": 3,
      "saves": 9,
      "profileVisits": 14,
      "newFollowers": 2,
      "engagementRate": 0.0922
    }
  ],
  "nextCursor": null
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | Invalid `period`, `limit`, or `before` cursor |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `403` | `private_account_no_analytics` | Account has `isPrivate: true` |
| `403` | `creator_studio_disabled` | Account has `enableCreatorStudio: false` |

---

## Curl Example

```bash
curl -i "http://localhost:4002/analytics/me/posts?period=30d&limit=20" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"items":[{"postId":"674c1a009a1b2c3d4e5f6780","impressions":640,"engagementRate":0.0922}],"nextCursor":null}
```

---

## Related Endpoints

- [Get Creator Analytics Overview](./analytics-overview.md)
- [Get Content Deep Dive](./analytics-content-detail.md)
