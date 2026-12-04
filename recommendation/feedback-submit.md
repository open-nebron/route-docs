# Submit Feed Negative Feedback

Records an idempotent negative signal (`not_interested`, `show_fewer_like_this`, or `mute_author`), publishes `core.rec.feedback` to `nebron.events`, and invalidates the viewer's cached feed.

## Endpoint
`POST /recommendations/feedback`

## Authentication
Bearer JWT (`RS256`, issued by `auth-service`). Rate limit: **30 requests/minute** per user.

## Request Body
```json
{
  "targetType": "content",
  "targetId": "66b0123456789abcdef01234",
  "reason": "not_interested"
}
```
- `targetType`: `'content' | 'author' | 'topic'`
- `targetId`: Content ID, author user ID, or hashtag (normalized lowercase without `#`)
- `reason`: `'not_interested' | 'show_fewer_like_this' | 'mute_author'`

## Responses
- **204 No Content**: Signal upserted and caches invalidated.
- **400 Bad Request**: Validation failure.
- **429 Too Many Requests**: Rate limit exceeded (`Retry-After` header set).
