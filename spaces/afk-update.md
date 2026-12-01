# Space AFK Channel Configuration (`PATCH /spaces/:id/afk` & `GET /internal/spaces/:id/afk`)

Configures the AFK voice channel and idle timeout for a space, or disables automatic AFK moves (`channelId: null`).

---

## Public Endpoint (`spaces-service`)
- **Method**: `PATCH`
- **Path**: `/spaces/:id/afk`
- **Authentication**: `Bearer <accessToken>` (`spaces` audience)
- **Permissions**: Requires `MANAGE_SPACE`.

### Request Body
| Field | Type | Constraints | Description |
|---|---|---|---|
| `channelId` | `string \| null` | 24-hex voice channel ObjectId or `null` | Target AFK channel in the same space (`400 invalid_afk_channel` if non-voice or other space) |
| `timeoutSeconds` | `number` | Integer `60..3600` (default `300`) | Idle duration (muted & not speaking) before moving to AFK |

### Response (`200 OK`)
```json
{
  "afkChannelId": "674d1a000000000000000002",
  "afkTimeoutSeconds": 300
}
```

---

## Internal Endpoint (`spaces-service`)
- **Method**: `GET`
- **Path**: `/internal/spaces/:id/afk`
- **Authentication**: `X-Internal-Token: <INTERNAL_TOKEN>`
- Used by `voice-service` periodic monitor (`pollSpaceVoiceRooms`) to check AFK destination and timeout for active voice rooms.
