# Get Reels Feed (`GET /reels`)

Returns paginated short vertical video reels from users followed by the authenticated user and self, sorted chronologically descending.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/reels`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience must include `"core"`)
- **Service**: `core-api` (Port: `4002`)

---

## Query Parameters

| Parameter | Type | Required | Constraints | Description |
|---|---|---|---|---|
| `cursor` | `string` | No | Opaque base64url cursor | Cursor from previous `nextCursor` |
| `limit` | `integer` | No | `1`–`20` (default `10`) | Page size |

---

## Response

### 200 OK

```json
{
  "items": [
    {
      "id": "674c1b009a1b2c3d4e5f6781",
      "authorId": "6b0ba73a722686b4a2cff69f",
      "caption": "Morning walk #nature",
      "videoUrl": "https://media.nebron.com/reels/sample.mp4",
      "thumbnailUrl": "https://media.nebron.com/reels/sample.jpg",
      "blurhash": "L6PZfSi_.AyE_3t7t7R**0o#DgR4",
      "duration": 14.5,
      "viewCount": 120,
      "likeCount": 18,
      "commentCount": 4,
      "saveCount": 2,
      "shareCount": 1,
      "likedByMe": false,
      "savedByViewer": false,
      "createdAt": "2026-12-01T12:00:00.000Z",
      "updatedAt": "2026-12-01T12:00:00.000Z",
      "author": {
        "userId": "6b0ba73a722686b4a2cff69f",
        "username": "alex.smith",
        "name": "Alex Smith",
        "avatarUrl": null,
        "verified": true,
        "isFollowing": true
      }
    }
  ],
  "nextCursor": null
}
```
