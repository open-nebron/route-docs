# Conversation Encryption Lock (`POST /conversations/:id/encryption`)

End-to-end encryption lock mechanism for 1:1 DM conversations in `chat-service`.

---

## Behavior Overview

1. Unlocked conversations (`encryptionLocked: false`) allow legacy/plaintext messaging and remain searchable in Meilisearch.
2. When either participant clicks **Enable encryption** (`POST /conversations/:id/encryption`) or sends the first message with `encrypted: true` and a valid Signal Protocol `envelope`:
   - `conversations.encryption_locked` is set to `true`.
   - A `conversation.encryption_locked` event is broadcast on `ws:conv:{id}` to connected participants.
3. Once `encryptionLocked` is `true`, the lock is **irreversible** for 1:1 DMs to prevent silent downgrade attacks:
   - Any subsequent HTTP or WebSocket send with `encrypted !== true` is rejected with `encryption_required` (HTTP `403` / WS error).
   - Encrypted messages store `body = null`, `encrypted = true`, and `envelope` JSON in ScyllaDB `messages`.
   - Encrypted messages are excluded from Meilisearch indexing (`body` never reaches search).

---

## Explicit Lock Endpoint

- **Method**: `POST`
- **Path**: `/conversations/:id/encryption`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience `"chat"`, must be a member of the conversation)
- **Rate Limit**: 30 requests per minute

### 200 OK Response
```json
{
  "data": {
    "id": "b1f2e3c4-5678-4012-9abc-def012345678",
    "encryption_locked": true,
    "encryptionLocked": true
  }
}
```
