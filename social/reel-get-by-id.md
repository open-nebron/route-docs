# Get Single Reel (`GET /reels/:id`)

Returns a single enriched reel by ID, enforcing block relationships and private account visibility rules.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/reels/:id`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience must include `"core"`)
- **Service**: `core-api` (Port: `4002`)

---

## Path Parameters

| Parameter | Type | Required | Constraints | Description |
|---|---|---|---|---|
| `id` | `string` | Yes | 24-character hex ObjectId | Target reel ID |

---

## Response

### 200 OK

Returns the enriched `ReelResponse` object (including buffered Redis view counts, `likedByMe`, `savedByViewer`, and author profile / `isFollowing`).

```json
{
  "id": "674c1b009a1b2c3d4e5f6781",
  "authorId": "6b0ba73a722686b4a2cff69f",
  "caption": "Dark 🌒",
  "videoUrl": "https://media.nebron.com/reels/sample.mp4",
  "thumbnailUrl": null,
  "blurhash": null,
  "duration": 12,
  "viewCount": 1,
  "likeCount": 0,
  "commentCount": 0,
  "saveCount": 0,
  "shareCount": 0,
  "likedByMe": false,
  "savedByViewer": false,
  "createdAt": "2026-12-08T12:00:00.000Z",
  "updatedAt": "2026-12-08T12:00:00.000Z",
  "author": {
    "userId": "6b0ba73a722686b4a2cff69f",
    "username": "maheshsaini10101",
    "name": "maheshsaini10101",
    "avatarUrl": null,
    "verified": false,
    "isFollowing": false
  }
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `403` | `blocked` | Viewer and reel author have an active block pair |
| `403` | `private_account` | Author's account is private and viewer is not an accepted follower |
| `404` | `reel_not_found` | Invalid ObjectId, deleted reel, or banned non-self author |

---

## Client Consumers

- **Web (`web-frontend`)**: `/reels/[id]` (`app/(app)/reels/[id]/page.tsx`) fetches the target reel and prepends it at index `0` inside `ReelsFeed`.
- **Mobile (`mobile-app`)**: `/reels/[id]` (`src/app/reels/[id].tsx`, optional `?userId=...`) resolves cached reel data synchronously when available, falls back to `GET /reels/:id`, and orders `[targetReel, ...remainingUserReels, ...feedReels]` in `ReelsViewer`.
