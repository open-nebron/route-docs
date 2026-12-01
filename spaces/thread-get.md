# Get Message Thread (`GET /conversations/:id/messages/:messageId/thread`)

Retrieves thread metadata and parent message preview for a channel message.

- **Method**: `GET`
- **Path**: `/conversations/:id/messages/:messageId/thread`
- **Service**: `chat-service` (`4003`)
- **Authentication**: `Bearer <accessToken>` (`chat` audience)
- **Permissions**: Requires `VIEW_CHANNEL` and `READ_MESSAGE_HISTORY`.

## Response (`200 OK`)
Returns `{ "thread": { ... }, "parentMessage": { "id", "conversationId", "senderId", "body", "createdAt", "deleted", "author" } }`. If the parent message was deleted, `parentMessage.deleted` is `true` and `body` is `"[Message deleted]"` while the thread remains accessible.

- **Errors**: `403 not_a_member`, `404 thread_not_found`
