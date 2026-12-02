# Contact CSV Upload & Friend Matching (`POST /contacts/upload`, `GET /contacts/uploads/latest`)

Matches an uploaded CSV export of contacts (from Google Contacts, Apple Contacts, or Excel) against registered Nebron accounts using salted SHA-256 hashes without storing plaintext contact lists.

---

## Route Overview

- **Method / Path**: `POST /contacts/upload` (`core-api:4002`, Web Proxy `/api/core/contacts/upload`)
- **Latest Sync Status**: `GET /contacts/uploads/latest` (`60/min`)
- **Authentication**: Bearer JWT required
- **Rate Limit**: `3` uploads / hour per user (`ratelimit:contacts_upload`)

---

## Request (`multipart/form-data`)

- **`file`**: CSV file (`<= 5 MB`, `<= 5000` rows) containing case-insensitive header columns such as `name`, `email`, `phone` (or Google Contacts equivalents `First Name`, `Last Name`, `E-mail 1 - Value`, `Phone 1 - Value`).

---

## Privacy & Matching Behavior

1. Parses CSV server-side with `papaparse`; normalizes emails (`trim().toLowerCase()`) and phone numbers (`trim`, digits + optional leading `+`).
2. Computes `sha256(normalized + SERVER_HASH_SALT)` in memory.
3. Calls `auth-service` `POST /internal/users/by-email-hash` for email hashes and checks `profiles.phone_hash` for phone hashes.
4. Filters out caller self-matches, banned users, and blocked relationships (`getBlockedUserIds`).
5. Persists only a salted aggregate audit digest (`contactsHash`, `contactCount`, `matchedCount`, `uploadedAt`, `expiresAt = +30 days` TTL) in `contacts_uploads` — **zero plaintext emails or phone numbers are persisted**.

---

## Response (`200 OK`)

```json
{
  "totalParsed": 12,
  "matched": [
    {
      "userId": "usr_123",
      "username": "alice",
      "name": "Alice",
      "avatarUrl": "https://media.nebron.com/...",
      "verified": true,
      "isFollowing": false
    }
  ],
  "unmatchedEmails": ["pal@example.com"],
  "uploadedAt": "2026-12-02T14:40:00.000Z"
}
```
