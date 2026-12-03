# Own Key Devices Management (`GET /keys/me/devices`, `DELETE /keys/devices/:deviceId`)

Manage E2E devices registered by the authenticated user in `core-backend`.

---

## List Own Devices (`GET /keys/me/devices`)

- **Authentication**: `Bearer <accessToken>`
- **200 OK**:
```json
{
  "devices": [
    {
      "deviceId": "device-uuid",
      "registrationId": 12345,
      "identityPublicKey": "<base64>",
      "preKeyCount": 42,
      "createdAt": "2026-12-03T12:00:00.000Z",
      "updatedAt": "2026-12-03T12:00:00.000Z"
    }
  ]
}
```

---

## Unlink Device (`DELETE /keys/devices/:deviceId`)

- **Authentication**: `Bearer <accessToken>`
- **Side Effects**:
  - Deletes `{ userId, deviceId }` from `user_keys`.
  - Emits `device_removed` to `ws:user:{userId}` and `keys.device_removed` to `nebron.events`.
- **Responses**:
  - `204 No Content` on success
  - `404` (`key_bundle_not_found`) if the device is not registered for this user
