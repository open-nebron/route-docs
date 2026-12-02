# Delete Custom Emoji (`POST /spaces/:id/emojis/:emojiId/delete` & `DELETE /spaces/:id/emojis/:emojiId`)

Deletes a custom emoji from the space registry, removes the backing S3/R2 object on a best-effort basis, and invalidates Redis emoji cache.

---

## Route Overview
- **Methods**: `POST /spaces/:id/emojis/:emojiId/delete` (and `DELETE /spaces/:id/emojis/:emojiId`)
- **Authentication**: `Bearer <accessToken>` (`spaces` audience)
- **Permissions**: Requires `MANAGE_SPACE`.

## Response
- `204 No Content`
- Logs `emoji_deleted` in `space_audit_log`.
