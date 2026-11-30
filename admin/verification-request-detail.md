# Get Verification Request Detail (`GET /admin/verification-requests/:id`)

Returns full details for a single verification request including the requester's complete profile and their 10 most recent non-deleted posts for admin review.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/admin/verification-requests/:id`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience `"core"`, `admin` role required)
- **Rate Limit**: Default Fastify threshold
- **Service**: `core-api` (Port: `4002`)

---

## Request

### Headers
| Header | Value | Required | Description |
|---|---|---|---|
| `Authorization` | `Bearer <ACCESS_TOKEN>` | Yes | Admin RS256 JWT access token issued by `auth-service` |

### Path Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | `string` | Yes | Verification request ID (24-character hex ObjectId) |

### Body Parameters
None.

---

## Response

### 200 OK
Full request detail with requester profile and recent posts.

```json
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
    "verified": false
  },
  "recentPosts": [
    {
      "id": "674c1a009a1b2c3d4e5f6780",
      "body": "Golden hour #photography",
      "imageUrl": null,
      "likeCount": 42,
      "commentCount": 5,
      "createdAt": "2026-11-29T18:10:00.000Z"
    }
  ]
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `invalid_id` | Request ID is not a valid ObjectId |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `403` | `forbidden` | Caller does not hold admin privileges |
| `404` | `not_found` | Verification request does not exist |

---

## Curl Example

```bash
curl -i http://localhost:4002/admin/verification-requests/674d10009a1b2c3d4e5f7001 \
  -H "Authorization: Bearer <ADMIN_ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"id":"674d10009a1b2c3d4e5f7001","status":"pending","recentPosts":[]}
```

---

## Related Endpoints

- [List Verification Requests](./verification-requests-list.md)
- [Approve Verification Request](./verification-request-approve.md)
- [Reject Verification Request](./verification-request-reject.md)
