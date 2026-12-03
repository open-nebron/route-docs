# Group & Channel End-to-End Encryption

End-to-end encryption behavior for group conversations (`kind: "group"`) and Space text channels (`kind: "channel"` / `"thread"`) in `chat-service`.

---

## Protocol Model (Signal Sender Keys)

Unlike 1:1 DMs (which encrypt every message pairwise via Double Ratchet), groups and Space text channels use **Signal Sender Keys**:

1. Each sending member generates a random `distributionId` and Signal `SenderKeyDistributionMessage` in their local WebCrypto/Signal worker (`createGroupSenderKey`).
2. The sender distributes that key pairwise to current conversation members via `POST /conversations/:id/sender-keys` using each recipient's 1:1 X3DH/Double Ratchet session (see [sender-key-distribution.md](./sender-key-distribution.md)).
3. Messages are encrypted **once** with the sender's chain key and sent as a single payload with:
   - `encrypted: true`
   - `group_encrypted: true` (optional boolean flag echoed in responses and WS frames)
   - `envelope`: `{ type: "sender_key", ciphertext, senderDeviceId, distributionId }`
4. Server sets `body = null`, stores `encrypted = true` and `envelope` JSON in ScyllaDB `messages`, fans out the envelope to conversation members, and skips Meilisearch indexing and mention parsing.

---

## Conversation Encryption Lock & Downgrade Protection

- Enabling encryption on a group (`POST /conversations/:id/encryption`) or publishing a sender key distribution sets `conversations.encryption_locked = true` and broadcasts WS `conversation.encryption_locked`.
- Space channels inherit `encryptionLocked` from the parent Space (`POST /internal/spaces/:spaceId/encryption` or `POST /internal/channels`).
- While `encryption_locked` is `true`, plaintext sends (`encrypted !== true`) are rejected with `403` `encryption_required`.
- Groups stay permanently mixed-state with history: pre-encryption messages keep their original plaintext `body`; post-encryption messages use `envelope` only.

---

## Key Rotation on Membership Changes (Forward Secrecy)

- **Member Added / Joined** (`POST /conversations/:id/members`, `POST /conversations/join/:code`, or `POST /internal/spaces/:spaceId/rotation-required`):
  - If the conversation has `encryptionLocked: true`, `chat-service` broadcasts WS `conversation.sender_key_rotation_required` with `{ conversationId, reason: "member_added", userIds, at }` to `ws:conv:{id}`.
  - Clients rotate to a fresh `distributionId` on send so the newly joined member cannot decrypt messages sent prior to joining, while distributing the new key to all current members.
- **Member Removed / Left** (`DELETE /conversations/:id/members/:userId` or Space kick):
  - `chat-service` removes the departed member's stored distributions (`sender_keys` row deletion) and broadcasts `conversation.sender_key_rotation_required` with `{ reason: "member_removed" | "member_left" }`.
  - Remaining members generate and distribute a new `distributionId` excluding the removed user, preventing them from reading future messages.
