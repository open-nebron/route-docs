# Sticker Message Reactions (`PUT`/`DELETE .../reactions/sticker/:stickerId`)

Allows users to react to chat messages with an accessible sticker, stored cleanly in `message_reactions` (`emoji = "sticker:<stickerId>"`) and hydrated with `stickerUrl` & `stickerName`.

- **Add Sticker Reaction**: `PUT /conversations/:id/messages/:messageId/reactions/sticker/:stickerId` (`60/min`)
- **Remove Sticker Reaction**: `DELETE /conversations/:id/messages/:messageId/reactions/sticker/:stickerId` (`60/min`)
- **Compatibility**: `PUT/DELETE /conversations/:id/messages/:messageId/reactions/:emoji` also supports URL-encoded `sticker:<stickerId>` values up to 80 characters.
- **Hydration**: `ReactionSummary` entries beginning with `sticker:` are enriched with `{ stickerId, stickerUrl, stickerName }` from Redis (`sticker_meta:{id}`, 5m TTL) / `GET /internal/stickers/batch` so reaction pills render animated sticker thumbnails.
