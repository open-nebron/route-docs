# Moderation of Encrypted Messages (`GET /admin/reports/:id`)

Describes admin moderation report behavior when the reported target (`targetType: "message"`) is an end-to-end encrypted chat message.

---

## Overview

- **Service**: `core-api` (`reports.service.ts`) querying `chat-service` `/internal/conversations/:conversationId/messages/:messageId`
- **Access**: Admin users only (`isAdmin: true`, `403 not_admin` otherwise)

---

## Server Redaction Behavior

When `data.message.encrypted === true` on a reported message:

1. Server does **not** have plaintext access (`body` is `null` in ScyllaDB).
2. Raw Signal `envelope` ciphertext is stripped from the admin moderation payload (`target.envelope` is omitted).
3. `target` returns a structured metadata-only object:
   - `id`: message TimeUuid
   - `conversationId`: conversation UUID
   - `senderId`: sender user ID
   - `createdAt`: message timestamp
   - `deleted`: boolean deletion status
   - `encrypted`: `true`
   - `placeholder`: `"[encrypted]"`
   - `body`: `"[Encrypted message — content not available to server]"`

### Example Admin Detail Payload (`target`)
```json
{
  "id": "a1b2c3d4-0000-1000-8000-000000000001",
  "conversationId": "b1f2e3c4-5678-4012-9abc-def012345678",
  "senderId": "user-uuid",
  "createdAt": "2026-12-03T15:00:00.000Z",
  "deleted": false,
  "encrypted": true,
  "placeholder": "[encrypted]",
  "body": "[Encrypted message — content not available to server]"
}
```
