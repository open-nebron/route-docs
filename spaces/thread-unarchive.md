# Unarchive Thread (`POST /threads/:threadId/unarchive`)

Re-opens an archived thread for new replies.

- **Method**: `POST`
- **Path**: `/threads/:threadId/unarchive`
- **Service**: `chat-service` (`4003`)
- **Authentication**: `Bearer <accessToken>` (`chat` audience)
- **Permissions**: Caller must be the thread creator (`createdBy`) or have `MANAGE_MESSAGES` in the channel.

## Response (`200 OK`)
`{ "thread": { ... } }` with `archivedAt: null`. Emits WebSocket `thread.updated`.
