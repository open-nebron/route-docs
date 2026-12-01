# Mute Space Channel (`POST /spaces/:id/channels/:chId/mutes`)

Mutes or unmutes notifications for a specific channel within a space for the authenticated member.

- **Method**: `POST`
- **Path**: `/spaces/:id/channels/:chId/mutes`
- **Service**: `spaces-service` (`4005`)
- **Authentication**: `Bearer <accessToken>` (audience `spaces`, active member required)

## Request Body
```json
{
  "duration": "week"
}
```
Allowed values for `duration`: `"hour"`, `"8hours"`, `"week"`, `"forever"`, or `null` (unmutes).

## Response
- `204 No Content`
- `403 not_a_member`
- `404 channel_not_found`
