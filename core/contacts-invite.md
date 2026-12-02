# Send Contact Invitations (`POST /contacts/invite`)

Sends email invitations with unique 16-character invite codes via Resend to contacts who are not yet registered on Nebron.

---

## Route Overview

- **Method / Path**: `POST /contacts/invite` (`core-api:4002`, Web Proxy `/api/core/contacts/invite`)
- **Authentication**: Bearer JWT required
- **Rate Limit**: `20` requests / day per user (`ratelimit:contacts_invite`)

---

## Request Body

```json
{
  "emails": ["friend1@example.com", "friend2@example.com"]
}
```
- `emails`: `1..100` valid email addresses (deduplicated & lowercased).

---

## Storage & Delivery Behavior

- Sends an email via `https://api.resend.com/emails` (`RESEND_API_KEY`) linking to `{WEB_PUBLIC_URL}/register?invite={inviteCode}` (`30-day` expiry). In local/test environments without `RESEND_API_KEY`, delivery is logged cleanly.
- Stores `email` as a salted SHA-256 hash (`sha256(email + SERVER_HASH_SALT)`) and `emailPlain` as AES-256-GCM ciphertext (`iv:tag:ciphertext`) in `invites` (`nebron_core`) — **no unencrypted emails are persisted**.

---

## Response (`200 OK`)

```json
{
  "sent": 2,
  "failed": [],
  "invites": [
    {
      "id": "674f...",
      "email": "friend1@example.com",
      "status": "pending",
      "inviteCode": "zTf4kpIQ1xqSsz8q",
      "acceptedByUserId": null,
      "acceptedAt": null,
      "expiresAt": "2027-01-01T14:40:00.000Z",
      "createdAt": "2026-12-02T14:40:00.000Z"
    }
  ]
}
```
