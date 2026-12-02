# Internal: Lookup Users by Email Hash (`POST /internal/users/by-email-hash`)

Internal endpoint on `auth-service` called by `core-api` during CSV contact matching to find registered accounts without exchanging plaintext contact emails.

---

## Route Overview

- **Method / Path**: `POST /internal/users/by-email-hash` (`auth-service:4001`)
- **Authentication**: `x-internal-token` header (or `Bearer <INTERNAL_TOKEN>`) matching `INTERNAL_TOKEN`

---

## Schema & Backfill

- `nebron_auth.users.email_hash`: indexed string storing `sha256(normalizedEmail + SERVER_HASH_SALT)`.
- Populated automatically on `/auth/register`, and backfilled idempotently at boot via `Database.backfillEmailHashes(SERVER_HASH_SALT)`.

---

## Request Body

```json
{
  "hashes": ["a1b2c3..."]
}
```
- `hashes`: Array of salted SHA-256 hex digests (max `5000`).

---

## Response (`200 OK`)

```json
{
  "users": [
    {
      "userId": "674e...",
      "emailHash": "a1b2c3...",
      "username": "alice",
      "name": "Alice",
      "avatarUrl": null,
      "verified": false
    }
  ]
}
```
Queries `users` where `email_hash IN hashes` and `status === 'active'`, and best-effort enriches profile metadata via `CORE_URL/internal/users/batch` when configured.
