# Internal: Space Channel Unread Summary (`GET /internal/spaces/unread` & `GET /spaces/:id/unread`)

Returns per-channel unread message counts and mention flags backed by ScyllaDB `channel_read_state`.

---

## Internal Endpoint (`chat-service`)
- **Method**: `GET` (also `POST`)
- **Path**: `/internal/spaces/unread?userId=<id>&spaceId=<spaceId>` (also accepts JSON body `{ userId, spaceId }`)
- **Authentication**: `x-internal-token: <INTERNAL_TOKEN>`

### Response (`200 OK`)
```json
{
  "channels": [
    {
      "channelId": "<conversationId>",
      "spaceChannelId": "<spaceChannelId>",
      "conversationId": "<conversationId>",
      "unreadCount": 2,
      "hasMention": true,
      "lastMessageAt": "2026-12-01T15:00:00.000Z"
    }
  ],
  "spaceHasMention": true
}
```

## Public User Proxy Endpoint (`spaces-service`)
- **Method**: `GET`
- **Path**: `/spaces/:id/unread`
- **Authentication**: `Bearer <accessToken>` (`spaces` audience, active member required)
- Filters to channels visible (`VIEW_CHANNEL`) to the caller and maps `channelId` to Space channel ObjectIds, returning `{ channels, spaceUnreadCount, spaceHasMention }`.

## Related Internal Endpoints
- `POST /internal/channels/:conversationId/system-message` (`chat-service`): inserts `kind = "system"`, `senderId = null` messages (`member_joined`, `member_left`, `member_kicked`, `role_changed`, `channel_created`, `pin_added`) and emits `chat.message.system`.
- `GET /internal/spaces/:id/mutes/:userId?channelId=<chId>` (`spaces-service`): checks active space/channel mutes.
- `POST /internal/spaces/:id/resolve-mentions` (`spaces-service`): resolves `@role` and `@everyone` targets visible in a channel.
