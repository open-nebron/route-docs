# Send Channel Message & Space Mentions (`POST /conversations/:id/messages`)

Space text channels map to `conversations` with `kind = "channel"` in `chat-service`. Sending and reading messages in channels follow these SPACES-1 semantics:

## Mentions (`@username`, `@role`, `@everyone`)
- `@username`: Resolved case-insensitively via `core-backend` (`/users/resolve-usernames`), cached in Redis.
- `@role`: Case-insensitive role name match resolved via `spaces-service` (`POST /internal/spaces/:id/resolve-mentions`), scoped to members who hold the role AND have `VIEW_CHANNEL` in the target channel.
- `@everyone`: Gated by `MENTION_EVERYONE` permission (`1n << 13n`). If missing, `@everyone` is treated as plain text and does not ping members.
- Resolved user IDs are stored in `messages.mentions`, indexed in `mentions_by_user`, published as `chat.message.mentioned` events, and delivered over WebSocket `ws:user:{userId}` as `{ type: "space.mention", payload: { spaceId, channelId, conversationId, messageId, senderId, messagePreview, muted } }`.

## Block Filtering (B2)
- If user A blocks user B, messages sent by B in shared channels are filtered from `GET /conversations/:id/messages`, `GET /conversations/:id/messages/:messageId`, `GET /conversations/:id/messages/pinned`, live WebSocket `message.new` frames, and mention notifications in both directions.
- System messages (`kind = "system"`, `senderId = null`) remain visible.
