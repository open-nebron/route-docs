# Internal: Lookup User Emails by IDs (`POST /internal/users/emails`)

Internal `auth-service` route used by `notifications-service` to resolve recipient emails for email digests.

- **Service**: `auth-service` (Port `4001`)
- **Authentication**: `x-internal-token` header (or `Authorization: Bearer <INTERNAL_TOKEN>`) matching `INTERNAL_TOKEN`

### Request Body
```json
{
  "userIds": ["user-id-1", "user-id-2"]
}
```
- `userIds`: Array of non-empty strings (max `500`)

### Response (`200 OK`)
```json
{
  "users": [
    {
      "userId": "user-id-1",
      "email": "alice@example.com"
    }
  ]
}
```
