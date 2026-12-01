# Mute Space (`POST /spaces/:id/mutes/space`)

Mutes or unmutes notifications for an entire space for the authenticated member. Unread counters continue to increment, while notification toasts and sounds are suppressed.

- **Method**: `POST`
- **Path**: `/spaces/:id/mutes/space`
- **Service**: `spaces-service` (`4005`)
- **Authentication**: `Bearer <accessToken>` (audience `spaces`, active member required)

## Request Body
```json
{
  "duration": "hour"
}
```
Allowed values for `duration`: `"hour"`, `"8hours"`, `"week"`, `"forever"`, or `null` (unmutes).

## Response
- `204 No Content`
- `403 not_a_member`
