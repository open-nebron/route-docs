# Remove Feed Negative Feedback

Removes an active negative feedback signal (for example, when clicking Undo or unmuting an author in Privacy Settings) and invalidates the viewer's feed cache.

## Endpoints
- `DELETE /recommendations/feedback/:targetType/:targetId` — Remove a single signal (`targetType` in `content | author | topic`)
- `DELETE /recommendations/feedback` — Reset all negative feedback signals for the current user

## Authentication
Bearer JWT (`RS256`, issued by `auth-service`). Rate limit: **30 requests/minute** per user.

## Responses
- **204 No Content**: Signal(s) deleted and caches invalidated.
- **429 Too Many Requests**: Rate limit exceeded.
