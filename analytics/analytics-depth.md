# Get Engagement Depth (`GET /analytics/me/content/:contentType/:contentId/depth`)

Returns granular engagement depth metrics (`like`, `comment`, `reply`, `reaction` with `topEmojis`, `save`, `share`, `viewLong`), `discussionScore`, `avgDepthPerUser`, and `topCommenters` (capped at 10) for an owned content item. Cached for 60 seconds in Redis.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/analytics/me/content/:contentType/:contentId/depth`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience must include `"core"`)
- **Rate Limit**: 120 requests per minute per user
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
Engagement depth breakdown and top commenters.

```json
{
  "impressions": 640,
  "reach": 480,
  "engagements": {
    "total": 72,
    "unique": 54,
    "breakdown": {
      "like": { "count": 42, "uniqueUsers": 42 },
      "comment": { "count": 5, "uniqueUsers": 4 },
      "reply": { "count": 4, "uniqueUsers": 3 },
      "reaction": {
        "count": 9,
        "uniqueUsers": 7,
        "topEmojis": [{ "emoji": "🔥", "count": 6 }]
      },
      "save": { "count": 9, "uniqueUsers": 9 },
      "share": { "count": 3, "uniqueUsers": 3 },
      "viewLong": { "count": 0, "uniqueUsers": 0 }
    }
  },
  "engagementRate": 0.1125,
  "avgDepthPerUser": 1.33,
  "uniqueEngagedUsers": 54,
  "discussionScore": 17.5,
  "topCommenters": [
    {
      "userId": "6b0ba73a722686b4a2cff6a0",
      "username": "maya.chen",
      "name": "Maya Chen",
      "avatarUrl": null,
      "commentCount": 3
    }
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
| `429` | `rate_limit_exceeded` | Exceeded 120 requests per minute |

---

## Curl Example

```bash
curl -i http://localhost:4002/analytics/me/content/post/674c1a009a1b2c3d4e5f6780/depth \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"impressions":640,"engagementRate":0.1125,"discussionScore":17.5,"topCommenters":[]}
```

---

## Related Endpoints

- [Get Content Deep Dive](./analytics-content-detail.md)
- [Get Content Speed](./analytics-speed.md)
