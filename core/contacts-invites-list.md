# List Sent Invitations (`GET /contacts/invites`)

Lists invitations previously sent by the authenticated user along with live status (`pending`, `accepted`, `expired`).

---

## Route Overview

- **Method / Path**: `GET /contacts/invites` (`core-api:4002`, Web Proxy `/api/core/contacts/invites`)
- **Authentication**: Bearer JWT required
- **Rate Limit**: `60` requests / minute per user (`ratelimit:contacts_read`)

---

## Response (`200 OK`)

```json
{
  "invites": [
    {
      "id": "674f...",
      "email": "friend1@example.com",
      "status": "accepted",
      "inviteCode": "zTf4kpIQ1xqSsz8q",
      "acceptedByUserId": "usr_new_456",
      "acceptedAt": "2026-12-02T15:00:00.000Z",
      "expiresAt": "2027-01-01T14:40:00.000Z",
      "createdAt": "2026-12-02T14:40:00.000Z"
    }
  ]
}
```
Decrypts `emailPlain` only for the inviting user (`inviterId === caller`) and dynamically evaluates expiration (`expiresAt < now`).
