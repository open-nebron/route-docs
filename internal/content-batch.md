# Internal: Batch Content Metadata Lookup

Batch-fetches posts and reels by ID with resolved media URLs, engagement counts, hashtags, and `isPrivate` author flags for privacy-safe recommendation enrichment.

## Endpoint
`POST /internal/content/batch`

## Authentication
`x-internal-token` header matching `INTERNAL_TOKEN` (`600/min` rate limit).

## Request Body
```json
{
  "postIds": ["66b0..."],
  "reelIds": ["66b1..."],
  "viewerId": "usr_123"
}
```

## Response (200 OK)
```json
{
  "posts": [
    {
      "postId": "66b0...",
      "id": "66b0...",
      "authorId": "usr_456",
      "body": "...",
      "imageUrl": null,
      "mentions": [],
      "hashtags": ["ai"],
      "likeCount": 12,
      "commentCount": 1,
      "saveCount": 2,
      "shareCount": 0,
      "likedByViewer": false,
      "savedByViewer": false,
      "createdAt": "2026-12-01T10:00:00.000Z",
      "isPrivate": false,
      "author": {
        "userId": "usr_456",
        "username": "alice",
        "name": "Alice",
        "avatarUrl": null,
        "verified": true,
        "isPrivate": false
      }
    }
  ],
  "reels": []
}
```

Also supplemented by sibling internal routes on `core-api`: `POST /internal/content/by-authors`, `POST /internal/content/discovery`, and `POST /internal/analytics/recent-impressions`.
