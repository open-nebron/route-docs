# Get Profile QR Code (`GET /users/:userId/qr`)

Generates or retrieves a cached 24-hour PNG QR code image encoding the public web profile URL for the requested user.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/users/:userId/qr`
- **Authentication**: None (public endpoint)
- **Rate Limit**: `60` requests / minute per client IP (`ratelimit:user_qr`)
- **Service**: `core-api` (Port: `4002`)

---

## Request

### Path Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `userId` | string | Yes | Target user's ID |

### Query Parameters
| Parameter | Type | Default | Allowed Values | Description |
|---|---|---|---|---|
| `size` | integer | `256` | `256`, `512` | Output PNG width and height in pixels |

---

## Encoded URL & Caching Behavior

- **Public accounts (`isPrivate: false`)**: encodes `{WEB_PUBLIC_URL}/{username}`.
- **Private accounts (`isPrivate: true`)**: encodes `{WEB_PUBLIC_URL}/u/{userId}` so usernames are not leaked via the QR payload; visiting the link still enforces private-account follow locks.
- **`WEB_PUBLIC_URL` resolution**: uses `WEB_PUBLIC_URL` (or `PUBLIC_WEB_URL`), falling back to the first HTTP(S) entry in `ALLOWED_ORIGINS` or `http://localhost:3000`.
- **Redis cache**: stored under `qr:{userId}:{size}` (base64 PNG) for `86400` seconds (`24h`). Cache keys for both `256` and `512` are invalidated when the user changes `username` or toggles `isPrivate`.

---

## Response

### 200 OK
- **`Content-Type`**: `image/png`
- **`Cache-Control`**: `public, max-age=86400`
- **Body**: Raw PNG binary buffer generated with `errorCorrectionLevel: "H"`.

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` / `invalid_qr_size` | `size` is not `256` or `512` |
| `404` | `user_not_found` | Target `userId` does not exist in `profiles` |
| `429` | `rate_limit_exceeded` | IP exceeded `60` requests per minute |

---

## Curl Example

```bash
curl -sSf "http://localhost:4002/users/674d10009a1b2c3d4e5f7001/qr?size=512" --output profile-qr.png
```
