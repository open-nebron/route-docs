# Get Content Engagement Speed (`GET /analytics/me/content/:contentType/:contentId/speed`)

Measures how quickly an owned content item received its first engagement (`timeToFirstEngagement` in seconds, `speedRating`: `viral | fast | average | slow | no_engagement`) and its engagement half-life (`halfLifeHours`).

---

## Route Overview

- **Method**: `GET`
- **Path**: `/analytics/me/content/:contentType/:contentId/speed`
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
Engagement velocity and half-life metrics.

```json
{
  "postedAt": "2026-11-29T18:10:00.000Z",
  "firstEngagementAt": "2026-11-29T18:12:45.000Z",
  "timeToFirstEngagement": 165,
  "firstEngagementType": "like",
  "speedRating": "viral",
  "halfEngagementsAt": "2026-11-29T22:40:00.000Z",
  "halfLifeHours": 4.5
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
curl -i http://localhost:4002/analytics/me/content/post/674c1a009a1b2c3d4e5f6780/speed \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"timeToFirstEngagement":165,"firstEngagementType":"like","speedRating":"viral","halfLifeHours":4.5}
```

---

## Related Endpoints

- [Get Content Decay](./analytics-decay.md)
- [Get Engagement Depth](./analytics-depth.md)
