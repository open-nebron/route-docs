# Get Retention & Engagement Curve (`GET /analytics/me/content/:contentType/:contentId/curve`)

Returns a 10% bucketed viewer drop-off retention curve for `reel` and `story` items, or a 7-day hourly engagement timeline (`hoursAfter`: `0..168`) for `post` items.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/analytics/me/content/:contentType/:contentId/curve`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience must include `"core"`)
- **Rate Limit**: 60 requests per minute per user
- **Service**: `core-api` (Port: `4002`)

---

## Request

### Headers
| Header | Value | Required | Description |
|---|---|---|---|
| `Authorization` | `Bearer <ACCESS_TOKEN>` | Yes | Valid RS256 JWT access token issued by `auth-service` |

### Path Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `contentType` | `string` | Yes | `"post" \| "reel" \| "story"` |
| `contentId` | `string` | Yes | Content ID (24-character hex ObjectId) |

### Body Parameters
None.

---

## Response

### 200 OK
For `reel` or `story`:
```json
{
  "contentType": "reel",
  "contentId": "674c1b009a1b2c3d4e5f6781",
  "totalViews": 910,
  "curve": [
    { "percent": 0, "viewers": 910 },
    { "percent": 10, "viewers": 860 },
    { "percent": 100, "viewers": 564 }
  ],
  "avgWatchedPercent": 72.4,
  "avgWatchSeconds": 16.0,
  "completions": 564,
  "completionRate": 0.6198
}
```

For `post`:
```json
{
  "contentType": "post",
  "contentId": "674c1a009a1b2c3d4e5f6780",
  "timeline": [
    { "hoursAfter": 0, "engagements": 18 },
    { "hoursAfter": 1, "engagements": 12 }
  ]
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | Invalid `contentType` or `contentId` ObjectId |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `403` | `forbidden` | Caller does not own the target content |
| `403` | `private_account_no_analytics` | Account has `isPrivate: true` |
| `403` | `creator_studio_disabled` | Account has `enableCreatorStudio: false` |
| `404` | `not_found` | Content does not exist |
| `429` | `rate_limit_exceeded` | Exceeded 60 requests per minute |

---

## Curl Example

```bash
curl -i http://localhost:4002/analytics/me/content/reel/674c1b009a1b2c3d4e5f6781/curve \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"contentType":"reel","totalViews":910,"completionRate":0.6198,"curve":[{"percent":0,"viewers":910}]}
```

---

## Related Endpoints

- [Get Content Deep Dive](./analytics-content-detail.md)
- [Get Content Decay](./analytics-decay.md)
