# Notification Preferences (`GET` / `PATCH /preferences`)

Read or update per-user notification delivery preferences.

- **Service**: `notifications-service` (Port `4008`)
- **Authentication**: Required (`Authorization: Bearer <access_token>`)

---

## 1. Get Preferences (`GET /preferences`)

Returns the authenticated user's notification preference settings.

---

## 2. Update Preferences (`PATCH /preferences`)

### Request Body
```json
{
  "emailDigest": true,
  "pushEnabled": true,
  "mutedTypes": ["mention", "like"]
}
```

All fields are optional:
- `emailDigest`: `boolean`
- `pushEnabled`: `boolean`
- `mutedTypes`: `string[]` (max `100` entries, non-empty strings)

### Response (`200 OK`)
Returns the updated preference document.
