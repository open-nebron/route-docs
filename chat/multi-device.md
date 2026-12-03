# Multi-Device E2E Encryption & Device Linking

Describes multi-device session establishment, per-device message fan-out, device linking, and device removal across `core-backend`, `chat-service`, and `web-frontend`.

---

## Per-Device Session Model

Each logged-in browser profile/device maintains its own Signal identity keypair, registration ID, and Double Ratchet sessions:

- `GET /keys/:userId` returns `devices[]` containing every registered device bundle for that user.
- When sending an encrypted 1:1 DM (or distributing a group Sender Key), the client encrypts the message **once per active peer device** AND **once per companion device** belonging to `currentUserId` (excluding `senderDeviceId`), producing:

```json
{
  "encrypted": true,
  "envelopes": [
    {
      "deviceId": "bob-phone",
      "recipientUserId": "bob-uuid",
      "envelope": { "type": 3, "ciphertext": "<base64>", "senderDeviceId": "alice-laptop" }
    },
    {
      "deviceId": "bob-tablet",
      "recipientUserId": "bob-uuid",
      "envelope": { "type": 3, "ciphertext": "<base64>", "senderDeviceId": "alice-laptop" }
    },
    {
      "deviceId": "alice-phone",
      "recipientUserId": "alice-uuid",
      "envelope": { "type": 3, "ciphertext": "<base64>", "senderDeviceId": "alice-laptop" }
    }
  ]
}
```

- `chat-service` stores all `envelopes` alongside backward-compatible primary `envelope` in ScyllaDB `messages`, returning `envelopes` in both HTTP responses and WebSocket `message.new` frames.
- Each recipient device selects its matching entry by `deviceId === myDeviceId`, decrypts inside its crypto worker, and caches the plaintext locally in its own AES-GCM IndexedDB store.

---

## Device Linking (`device_added`)

1. A newly logged-in device generates its identity bundle in the crypto worker and calls `POST /keys/publish`.
2. When a new `(userId, deviceId)` document is inserted in `user_keys`, `core-backend` emits:
   - `device_added` directly to `ws:user:{userId}`
   - `keys.device_added` to the Redis `nebron.events` stream
3. `chat-service`'s stream consumer relays `device_added` to `ws:conv:{conversationId}` for every conversation the user participates in.
4. Connected clients handle `device_added` by refreshing `GET /keys/:userId`, calling `establishSession` (X3DH + PQXDH) for the newly added device, and consuming one one-time prekey (`POST /keys/:userId/:deviceId/prekey-consumed`).

---

## Device Removal (`device_removed`)

- Users can view and unlink devices in `/settings/security` (`GET /keys/me/devices` and `DELETE /keys/devices/:deviceId`).
- Removing a device deletes its bundle from `user_keys` and emits `device_removed` (`keys.device_removed` -> `ws:user:{userId}` and `ws:conv:{conversationId}`).
- Active senders prune the removed `deviceId` from their device cache; new messages no longer include an envelope for the removed device.
