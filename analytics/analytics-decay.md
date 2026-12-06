# Get Content Decay (`GET /analytics/me/content/:contentType/:contentId/decay`)

Returns engagement distribution across age buckets (`0-6`, `6-12`, `12-24`, `24-48`, `48-168` hours after publish), highlighting `peakBucket` and `halfLifeHours`.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/analytics/me/content/:contentType/:contentId/decay`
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
Engagement decay buckets and half-life.

```json
{
  "buckets": [
    { "ageHours": "0-6", "engagements": 34, "rateVsPeak": 1.0 },
    { "ageHours": "6-12", "engagements": 14, "rateVsPeak": 0.4118 },
    { "ageHours": "12-24", "engagements": 7, "rateVsPeak": 0.2059 },
    { "ageHours": "24-48", "engagements": 3, "rateVsPeak": 0.0882 },
    { "ageHours": "48-168", "engagements": 1, "rateVsPeak": 0.0294 }
  ],
  "peakBucket": "0-6",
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
curl -i http://localhost:4002/analytics/me/content/post/674c1a009a1b2c3d4e5f6780/decay \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"peakBucket":"0-6","halfLifeHours":4.5,"buckets":[{"ageHours":"0-6","engagements":34,"rateVsPeak":1}]}
```

---

## Related Endpoints

- [Get Content Engagement Speed](./analytics-speed.md)
- [Get Retention & Engagement Curve](./analytics-curve.md)
