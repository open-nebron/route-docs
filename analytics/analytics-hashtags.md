# Get Hashtag Performance (`GET /analytics/me/hashtags`)

Aggregates impressions, reach, and engagement rates across hashtags used in the creator's posts and rates each hashtag (`high | medium | low`) relative to the creator's own baseline.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/analytics/me/hashtags`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience must include `"core"`)
- **Rate Limit**: 60 requests per minute per user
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
| `limit` | `integer` | No | `1`–`50` (default `20`) | Maximum hashtags to return |

---

## Response

### 200 OK
Per-hashtag performance array.

```json
{
  "hashtags": [
    {
      "tag": "photography",
      "posts": 6,
      "impressions": 3120,
      "reach": 2400,
      "avgEngagementRate": 0.104,
      "avgLikes": 38,
      "avgComments": 6,
      "verdict": "high"
    }
  ]
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | Invalid `period` or `limit` outside `1`–`50` |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `403` | `private_account_no_analytics` | Account has `isPrivate: true` |
| `403` | `creator_studio_disabled` | Account has `enableCreatorStudio: false` |
| `429` | `rate_limit_exceeded` | Exceeded 60 requests per minute |

---

## Curl Example

```bash
curl -i "http://localhost:4002/analytics/me/hashtags?period=30d&limit=20" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"hashtags":[{"tag":"photography","posts":6,"avgEngagementRate":0.104,"verdict":"high"}]}
```

---

## Related Endpoints

- [List Posts by Hashtag](../social/hashtag-posts.md)
- [Get Trending Hashtags](../social/hashtag-trending.md)
