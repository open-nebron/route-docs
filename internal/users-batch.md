# Internal: Batch User Summaries

Batch-fetches non-banned user summaries for enriching user recommendation responses.

## Endpoint
`POST /internal/users/batch`

## Authentication
`x-internal-token` header matching `INTERNAL_TOKEN` (`600/min` rate limit).

## Request Body
```json
{
  "userIds": ["usr_456", "usr_789"]
}
```

## Response (200 OK)
```json
{
  "users": [
    {
      "userId": "usr_456",
      "username": "alice",
      "name": "Alice",
      "avatarUrl": null,
      "verified": true,
      "isPrivate": false,
      "followerCount": 120
    }
  ]
}
```

Also supplemented by `POST /internal/users/viewable-content` and `POST /internal/users/recently-gained-followers` on `core-api`.
