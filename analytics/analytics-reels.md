# Get Creator Reels Analytics (`GET /analytics/me/reels`)

Returns per-reel performance metrics including watch duration, completion rate, replays, and engagement for reels authored by the caller.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/analytics/me/reels`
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
Paginated reel analytics rows.

```json
{
  "items": [
    {
      "reelId": "674c1b009a1b2c3d4e5f6781",
      "preview": "Quick editing workflow",
      "thumbnailUrl": "https://media.nebron.com/reels/thumb.jpg",
      "createdAt": "2026-11-28T12:00:00.000Z",
      "views": 910,
      "uniqueViews": 740,
      "watchSeconds": 14560,
      "avgWatchSeconds": 16,
      "completionRate": 0.62,
      "replays": 85,
      "likes": 120,
      "comments": 14,
      "shares": 11,
      "saves": 29,
      "newFollowers": 7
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
curl -i "http://localhost:4002/analytics/me/reels?period=30d&limit=20" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"items":[{"reelId":"674c1b009a1b2c3d4e5f6781","views":910,"completionRate":0.62}],"nextCursor":null}
```

---

## Related Endpoints

- [Get Creator Analytics Overview](./analytics-overview.md)
- [Get Retention Curve](./analytics-curve.md)
