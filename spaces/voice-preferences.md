# User Voice Preferences (`GET/PATCH /users/me/voice-preferences` & `GET /internal/users/:userId/voice-preferences`)

Manages per-user voice communication preferences: Push-to-Talk mode, PTT key binding, and AFK auto-move opt-out.

---

## Get My Voice Preferences
- **Method**: `GET`
- **Path**: `/users/me/voice-preferences`
- **Authentication**: `Bearer <accessToken>` (`spaces` audience)

### Response (`200 OK`)
```json
{
  "userId": "user-id",
  "pushToTalk": false,
  "pttKey": "`",
  "afkAutoMove": true
}
```

---

## Update My Voice Preferences
- **Method**: `PATCH`
- **Path**: `/users/me/voice-preferences`
- **Authentication**: `Bearer <accessToken>` (`spaces` audience)

### Request Body
| Field | Type | Description |
|---|---|---|
| `pushToTalk` | `boolean` | Enable/disable Push-to-Talk microphone gating |
| `pttKey` | `string` | KeyboardEvent `code` / key identifier (e.g. ``"`"``, `"KeyV"`, `"Space"`, max 32 chars) |
| `afkAutoMove` | `boolean` | Whether `voice-service` may move idle muted sessions into a space's AFK channel (`false` opts out) |

---

## Internal Lookup (`spaces-service`)
- **Method**: `GET`
- **Path**: `/internal/users/:userId/voice-preferences`
- **Authentication**: `X-Internal-Token: <INTERNAL_TOKEN>`
- Queried by `voice-service` AFK monitor before moving an idle participant.
