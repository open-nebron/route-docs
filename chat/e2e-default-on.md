# Default-On End-to-End Encryption Behavior

## Scope

Default-on E2E applies automatically to:
- Direct messages (`kind = 'direct'`)
- Group chats (`kind = 'group'`)
- Space text channels (`kind = 'channel'` where channel `kind = 'text'`)

Historical plaintext messages and `NULL` pre-migration rows remain readable as `'plaintext'` with no retroactive encryption.

---

## Message `encryption_status` & `recipient_encryption`

Stored in ScyllaDB `messages`:
- `'encrypted'`: all recipients have published keys and received Signal / Sender Key ciphertext (`body = null`, excluded from Meilisearch).
- `'partial'`: group or text channel where some members have keys (`encrypted: true`) and unkeyed members fall back to plaintext (`recipient_encryption: [{ userId, encrypted }]`).
- `'plaintext'`: recipients have no published keys yet (degraded fallback) or pre-migration rows (`encryption_status IS NULL`).

---

## Degraded Fallback, Warnings & Silent Auto-Upgrade

1. **Key Check:** Before sending, clients query `POST /api/core/keys/status` via `lib/crypto/peer-keys.ts` (and listen for `device_added` / `device_removed` WebSocket events).
2. **Peer Without Keys:**
   - DM composer shows a dismissible per-conversation session warning (`"⚠ {Name} hasn't updated the app yet. This message will not be encrypted."`) and gray lock pill.
   - Server accepts plaintext fallback and logs `recipient_no_keys:{senderId}:{peerId}` analytics.
3. **Mixed Groups / Channels & Auto-Upgrade:**
   - Composer displays yellow lock `"Encrypting for X of Y members"` and sends ciphertext envelopes for keyed members plus fallback plaintext + `recipientEncryption` for unkeyed members.
   - Once the missing member opens the app and publishes keys, the next message send detects the key and silently upgrades to `'encrypted'` without user action.
4. **Runtime Encrypt Failure Fallback:**
   - If local Signal encryption throws unexpectedly, the client prompts `"Could not encrypt this message. Try again or send unencrypted?"` (`Retry` / `Send unencrypted` / `Cancel`) and logs the error for debugging. If the user confirms `Send unencrypted`, it sends with `encryptionFallback: 'encrypt_error'`.
