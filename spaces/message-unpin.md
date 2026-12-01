# Unpin Channel Message (`DELETE /conversations/:id/messages/:messageId/pin`)

Removes a message pin in a channel or conversation and emits `chat.message.unpinned` + WebSocket `message.unpinned`.

- **Method**: `DELETE`
- **Path**: `/conversations/:id/messages/:messageId/pin`
- **Service**: `chat-service` (`4003`)
- **Authentication**: `Bearer <accessToken>` (`chat` audience)
- **Permissions**: Requires `MANAGE_MESSAGES` in space channels.
- **Rate Limit**: `30/min`

## Response
- `204 No Content`
- `403 missing_permission` / `404 message_not_found`
