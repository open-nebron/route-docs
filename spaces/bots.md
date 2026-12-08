# List Installed Bots (`GET /spaces/:id/bots`)

Lists bots installed in a Space along with Space encryption status.

- **Service**: `spaces-service` (Port `4005`)
- **Authentication**: Required (Space member JWT `Authorization: Bearer <access_token>`)

---

## Request

- Path parameter `:id`: Space UUID / ObjectId.

## Response (`200 OK`)
Returns the installed bot list and Space metadata (`encryptionEnabled`, installed bot entries with permissions and `isBot: true`).
