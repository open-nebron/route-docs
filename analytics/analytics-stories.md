# Get Creator Stories Analytics (`GET /analytics/me/stories`)

Returns per-story analytics including unique viewers, completion rate, forward/backward taps, exits, and replies.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/analytics/me/stories`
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
Paginated story analytics rows.

```json
{
  "items": [
    {
      "storyId": "674c1c009a1b2c3d4e5f6782",
      "preview": "Studio behind the scenes",
      "thumbnailUrl": "https://media.nebron.com/stories/thumb.jpg",
      "mediaType": "video",
      "createdAt": "2026-11-30T08:00:00.000Z",
      "uniqueViewers": 240,
      "totalViews": 275,
      "completionRate": 0.78,
      "tapsForward": 31,
      "tapsBack": 12,
      "exits": 18,
      "replies": 6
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
curl -i "http://localhost:4002/analytics/me/stories?period=30d&limit=20" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"items":[{"storyId":"674c1c009a1b2c3d4e5f6782","uniqueViewers":240,"completionRate":0.78}],"nextCursor":null}
```

---

## Related Endpoints

- [Get Creator Analytics Overview](./analytics-overview.md)
- [Get Retention Curve](./analytics-curve.md)
