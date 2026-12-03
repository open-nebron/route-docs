# Safety Number Verification & Known Limitations

Client-side E2E session verification, QR code fingerprinting, identity-change detection, and security limitations in `web-frontend`.

---

## 60-Digit Safety Number Verification

Every 1:1 encrypted DM computes a symmetric Signal Protocol safety number between the local identity public key and the peer's primary identity public key (`lib/crypto/worker.ts` `getSafetyNumber`, formatted as 12 groups of 5 digits, plus binary `scannable` fingerprint):

1. **Encryption Details Dialog**:
   - Opened from the clickable `"End-to-end encrypted"` badge or the `"Encryption details"` menu item in the conversation header.
   - Displays `"Verified"` / `"Not verified"` status backed locally by IndexedDB (`e2e_meta` key `verified_peer::<peerUserId>`).
2. **Compare Numbers (Manual)**:
   - Displays all 60 digits (`5 digits x 12 blocks`) with one-click copy and **"Mark as verified"** / **"Unmark verified"**.
3. **QR Code Verification**:
   - Generates a scannable QR image encoding `nebron://safety-number?peer=<userId>&fp=<scannableBase64>`.
   - Verifying a peer's scanned/pasted payload executes Signal's `verifyScannableFingerprint` inside the dedicated worker and marks the session verified only upon cryptographic match.

---

## Identity Key Change Detection

- When inspecting a peer's key bundle (`inspectPeerIdentity` / `checkPeerIdentity`), the worker compares the peer's current `identityPublicKey` against the locally recorded `identityPublicKey` in IndexedDB:
  - If changed (e.g., key reset or account reinstall), the worker clears `verified = false`, sets `identityChanged = true`, and records `previousIdentityPublicKey`.
  - The conversation thread renders a top warning banner: `"Security code changed. Verify before sending sensitive information."` with **"Verify safety number"** and **"Accept risk"** actions, plus a **"Key changed"** badge in the header until resolved.

---

## Known Limitations

- **No independent audit**: `@getmaapp/signal-wasm` is not independently audited; safety numbers and open-source WASM verification are the current mitigation prior to production audit.
- **Global search exclusion**: Encrypted messages are excluded from Meilisearch (`body = null`); per-conversation client-side local search decrypts messages on demand from IndexedDB.
- **Moderation visibility**: Admin reports on encrypted messages remain metadata-only (`[encrypted]` content placeholder).
- **Permanent mixed state**: Historical plaintext conversations stay plaintext; newly enabled/encrypted conversations enforce encryption going forward.
- **No sealed sender**: Sender and recipient metadata remain visible to routing/transport services.
- **Multi-device latency**: Each device uses an independent Signal session; linking new devices establishes pairwise sessions automatically on `device_added`.
- **Browser IndexedDB storage**: Subject to browser origin storage limits; each browser profile isolates its non-extractable AES-GCM key.
- **Scope exclusions**: Live stream chat, stories, reels, and feed remain unencrypted.
- **Group forward agreement**: Kyber1024 PQXDH protects 1:1 session setup (and Sender Key distribution transport); Sender Key group ratchets themselves remain symmetric.
