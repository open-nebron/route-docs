# Send Sticker Message (`POST /conversations/:id/messages/sticker`)

Sends an animated or static sticker into a DM, group, thread, or space channel, stored with `kind = 'sticker'` and fanned out over WebSockets (`message.new`).

- **Method / Path**: `POST /conversations/:id/messages/sticker` (`chat-service:4003`, Bearer JWT)
- **Web Proxy**: `/api/chat/conversations/:id/messages/sticker`
- **Rate Limit**: `30` requests / minute per user

## Request Body
```json
{
  "stickerId": "uuid",
  "replyToId": "optional-message-uuid"
}
```

## Behavior & Access Control
1. Validates conversation membership / space `ChannelChecks.send`, thread archive state, peer block state (`204 No Content` silent drop if blocked), and channel slow mode (`429 slow_mode`).
2. Calls `core-api` `GET /internal/stickers/:stickerId?userId=...&trackUsage=1` (`404 sticker_not_found`, `403 sticker_access_denied`).
3. Persists message in ScyllaDB `messages` with `kind = 'sticker'` and JSON `body` (`{ stickerId, packId, fileUrl, name, format, width, height }`).
4. Updates `user_conversations` inbox preview to `"[Sticker]"` and publishes `message.new` to `ws:conv:{id}` (skipped if DM request is pending).
5. Returns `201 Created` `{ data: formattedMessage }`.
