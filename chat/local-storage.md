# Encrypted Local Storage, Offline Queue & Local Search

Behavior specification for client-side encrypted IndexedDB persistence (`nebron_e2e_crypto`, version `2`) in `web-frontend`.

---

## Local Encryption Key Isolation

- Each browser profile generates a single non-extractable WebCrypto `AES-GCM-256` `CryptoKey` (`extractable: false`) inside the dedicated crypto Web Worker (`lib/crypto/worker.ts`).
- The `CryptoKey` is persisted directly via IndexedDB structured cloning in `local_crypto_keys` (`keyPath: deviceId`) and is **never** exported as JWK or raw bytes.
- Every record encrypted into `local_message_keys` or `offline_outbox` uses a fresh 96-bit random IV (`AES-GCM` with `additionalData = UTF8(deviceId)`).
- Encrypted local caches are strictly isolated per browser profile/device — ciphertext moved to another browser profile fails authentication (`DECRYPTION_FAILED`).
- Devices do **not** sync raw AES-GCM local caches directly; linked devices receive their own Signal envelopes from `message.envelopes` and re-encrypt into their own local IndexedDB store.

---

## Encrypted Message Cache (`local_message_keys`)

- Sent and decrypted DM/group messages (plus plaintext messages cached for offline reading/search) are stored encrypted at rest in `local_message_keys`:
  - Stored fields: `{ id, conversationId, deviceId, nonce, ciphertext, createdAt }`
  - Encrypted payload: `{ id, conversationId, senderId, body, sentAt, encrypted, metadata? }`
- On reload or offline navigation, `decryptDmMessages` and `decryptGroupChatMessages` check `loadLocalMessage(id)` first before falling back to Signal session decryption.

---

## Offline Outbox Queue (`offline_outbox`)

- When composing while offline (`navigator.onLine === false`) or disconnected:
  - If Signal sessions for target peer devices (or group sender key) already exist locally, the worker encrypts the envelopes immediately and stores the `OfflineOutboxItem` under the local AES-GCM key in `offline_outbox`.
  - If peer prekey bundles are unavailable offline (`hasSession === false`), the item is stored encrypted with `needsEncryptionOnFlush: true` inside `offline_outbox` until connectivity returns.
- On `online` / WebSocket reconnection (`flushOfflineOutbox`), queued items drain in strict FIFO `createdAt` order, fetch missing bundles if needed, transmit via WS/HTTP, cache confirmed plaintext in `local_message_keys`, and remove each item from `offline_outbox`.

---

## Local Per-Conversation Search

- Because Meilisearch never receives encrypted message bodies (`body = null`), in-thread search (`Cmd/Ctrl+F`) uses `cryptoClient.searchLocalMessages({ conversationId, query })`.
- As the user types, the crypto worker decrypts `local_message_keys` entries for that `conversationId` on demand inside the worker and matches against `body`.
- Encrypted conversations label the search bar **"Search this conversation (local only)"**. This searches only the device's local decrypted cache and does not replace global plaintext search.
