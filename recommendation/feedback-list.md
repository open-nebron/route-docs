# List Feed Negative Feedback Signals

Returns all active negative signals (`not_interested`, `show_fewer_like_this`, `mute_author`) for the authenticated user, sorted newest first.

## Endpoint
`GET /recommendations/feedback`

## Authentication
Bearer JWT (`RS256`, issued by `auth-service`). Rate limit: **30 requests/minute** per user.

## Responses

### 200 OK
```json
{
  "data": [
    {
      "targetType": "author",
      "targetId": "usr_456",
      "reason": "mute_author",
      "at": "2026-12-04T08:10:00.000Z",
      "author": {
        "userId": "usr_456",
        "username": "alice",
        "name": "Alice",
        "avatarUrl": null
      }
    }
  ]
}
```
