# Notifications Service (`notifications-service`)

Port: `4008` | Base URL: `http://localhost:4008`

Real-time user notification inbox, notification preference management, and browser Web Push / mobile Expo Push subscriptions.

## Endpoints

| Route | Method | Description | Doc |
|---|---|---|---|
| `/notifications` | `GET` | Paginated user notifications (`limit`, `before`) | [notifications.md](./notifications.md) |
| `/notifications/unread-count` | `GET` | Unread notification count | [notifications.md](./notifications.md) |
| `/notifications/read-all` | `PATCH` | Mark all user notifications read | [notifications.md](./notifications.md) |
| `/notifications/:id/read` | `PATCH` | Mark a single notification read | [notifications.md](./notifications.md) |
| `/preferences` | `GET` | Get notification preferences (`emailDigest`, `pushEnabled`, `mutedTypes`) | [preferences.md](./preferences.md) |
| `/preferences` | `PATCH` | Update notification preferences | [preferences.md](./preferences.md) |
| `/push/vapid-public-key` | `GET` | Fetch VAPID public key for browser Web Push | [push.md](./push.md) |
| `/push/subscribe` | `POST` | Register browser Web Push subscription | [push.md](./push.md) |
| `/push/subscribe` | `DELETE` | Remove browser Web Push subscription | [push.md](./push.md) |
| `/notifications/mobile/subscribe` | `POST` | Register Expo Push token (`ios` / `android`) | [push.md](./push.md) |
| `/notifications/mobile/subscribe` | `DELETE` | Unregister Expo Push token | [push.md](./push.md) |
| `/health` | `GET` | Service readiness (`mongo`, `redis`, `jwks`) | [health.md](./health.md) |
