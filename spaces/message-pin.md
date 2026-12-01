# Pin Channel Message (`POST /conversations/:id/messages/:messageId/pin`)

Pins a message inside a channel or conversation, emits `chat.message.pinned` + WebSocket `message.pinned`, and appends a `pin_added` system message in space channels.

- **Method**: `POST`
- **Path**: `/conversations/:id/messages/:messageId/pin`
- **Service**: `chat-service` (`4003`)
- **Authentication**: `Bearer <accessToken>` (`chat` audience)
- **Permissions**: Requires `MANAGE_MESSAGES` in space channels (`403 missing_permission`).
- **Rate Limit**: `30/min`

## Response
- `204 No Content`
- `403 missing_permission` / `403 not_a_member`
- `404 conversation_not_found` / `404 message_not_found`
