# Web Push & Mobile Push Endpoints

Endpoints for browser Web Push (`VAPID`) and mobile Expo Push subscriptions.

- **Service**: `notifications-service` (Port `4008`)

---

## 1. Get VAPID Public Key (`GET /push/vapid-public-key`)

- **Authentication**: None (Public)

### Response (`200 OK`)
```json
{
  "publicKey": "<base64url-vapid-public-key>"
}
```

---

## 2. Subscribe Browser Web Push (`POST /push/subscribe`)

- **Authentication**: Required (`Authorization: Bearer <access_token>`)

### Request Body
Accepts either nested `keys` or top-level `p256dh` / `auth`:
```json
{
  "endpoint": "https://fcm.googleapis.com/fcm/send/...",
  "keys": {
    "p256dh": "<p256dh-key>",
    "auth": "<auth-secret>"
  }
}
```

### Response (`201 Created`)
```json
{
  "ok": true,
  "subscription": { "...": "..." }
}
```

---

## 3. Unsubscribe Browser Web Push (`DELETE /push/subscribe`)

- **Authentication**: Required (`Authorization: Bearer <access_token>`)

### Request Body
```json
{
  "endpoint": "https://fcm.googleapis.com/fcm/send/..."
}
```

### Response (`200 OK`)
```json
{
  "ok": true,
  "removed": true
}
```

---

## 4. Subscribe Mobile Expo Push (`POST /notifications/mobile/subscribe`)

- **Authentication**: Required (`Authorization: Bearer <access_token>`)

### Request Body
```json
{
  "token": "ExponentPushToken[...]",
  "platform": "android",
  "deviceName": "Pixel 8"
}
```
- `platform`: `"ios"` or `"android"`
- `deviceName`: Optional string (max `120` chars)

### Response (`201 Created`)
```json
{
  "ok": true,
  "subscription": { "...": "..." }
}
```

---

## 5. Unsubscribe Mobile Expo Push (`DELETE /notifications/mobile/subscribe`)

- **Authentication**: Required (`Authorization: Bearer <access_token>`)

### Request Body
```json
{
  "token": "ExponentPushToken[...]"
}
```

### Response (`200 OK`)
```json
{
  "ok": true,
  "removed": true
}
```
