# Conversation Encryption Status & Derived Lock

End-to-end encryption status for `direct`, `group`, and Space `text` conversations is **automatically derived from recipient key availability** rather than a manual per-conversation toggle.

---

## Behavior Overview

1. **No Opt-In Toggle:**
   - There is no "Enable encryption" banner or manual lock dialog in private conversations.
   - `encryptionLocked` / `encryption_locked` returned by conversation endpoints (`POST /conversations`, `GET /conversations`) reflects whether any recipient has published E2E keys (`POST /internal/keys/status` on `core-backend`) or historical encryption was already active.
2. **Server Enforcement (`POST /conversations/:id/messages` & WS `message.send`):**
   - If recipients have published keys, plaintext sends are rejected with `403 Forbidden` (`encryption_required`).
   - If recipients have no published keys yet, plaintext falls back gracefully with `encryptionStatus: 'plaintext'` (DM) or `encryptionStatus: 'partial'` (mixed group/channel) until all participants publish keys.
3. **Legacy Endpoint Compatibility (`POST /conversations/:id/encryption`):**
   - Retained only as a backward-compatible idempotent endpoint; new clients derive encryption directly from `POST /keys/status`.
