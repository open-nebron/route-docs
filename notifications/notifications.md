# Notification Inbox Endpoints

Endpoints for fetching user notifications, unread counts, and read state transitions.

- **Service**: `notifications-service` (Port `4008`)
- **Authentication**: Required (`Authorization: Bearer <access_token>`)

---

## 1. List Notifications (`GET /notifications`)

### Query Parameters

| Parameter | Type | Default | Constraints | Description |
|---|---|---|---|---|
| `limit` | integer | `20` | `1–50` | Maximum notifications per page |
| `before` | string | — | Optional | Cursor for reverse-chronological pagination |

### Response (`200 OK`)
Returns the user's paginated notification list and pagination cursor/metadata.

---

## 2. Unread Count (`GET /notifications/unread-count`)

### Response (`200 OK`)
```json
{
  "unreadCount": 4
}
```

---

## 3. Mark All Read (`PATCH /notifications/read-all`)

Marks all unread notifications belonging to the authenticated user as read.

---

## 4. Mark Single Notification Read (`PATCH /notifications/:id/read`)

### Path Parameters
- `id`: Notification ID (`min 1` char).

Marks the target notification owned by the authenticated user as read.
