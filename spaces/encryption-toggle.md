# Space Channel Encryption Toggle (`POST /spaces/:id/encryption`)

Enables or disables End-to-End Encryption across all text channels in a Space (`spaces-service` -> `chat-service`).

---

## Authorization Rules

- **Enable (`enabled: true`)**: Allowed for the **Space owner** OR any member holding the `MANAGE_SPACE` permission.
- **Disable (`enabled: false`)**: Allowed for the **Space owner ONLY** (`403` `not_space_owner` if attempted by non-owner admins or members). Historical messages already stored encrypted remain encrypted (`[Unable to decrypt encrypted message]` if keys are unavailable; new messages resume plaintext).

---

## Endpoint

- **Method**: `POST`
- **Path**: `/spaces/:id/encryption`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT)

### Request Body
```json
{
  "enabled": true
}
```

### Server Side Effects
1. Updates `spaces.encryptionEnabled` in MongoDB (`PATCH /spaces/:id` can also update space fields).
2. Calls `chat-service` internal endpoint `POST /internal/spaces/:spaceId/encryption` (`{ "enabled": true | false }`) with `x-internal-token`.
3. `chat-service` updates `encryption_locked` on every channel/thread conversation belonging to `spaceId` and broadcasts `conversation.encryption_locked` (`{ conversationId, encryption_locked, encryptionLocked, spaceId, updatedBy }`) to `ws:conv:{id}`.
4. Newly created channels inside an encrypted Space (`POST /spaces/:id/channels` -> `POST /internal/channels`) automatically initialize with `encryptionLocked: true`.
5. When members join or are kicked from an encrypted Space, `spaces-service` notifies `chat-service` (`POST /internal/spaces/:spaceId/rotation-required`) so active channel clients rotate Sender Keys.

### 200 OK Response
```json
{
  "space": {
    "id": "674f1234abcd567890123456",
    "name": "Nebron Builders",
    "ownerId": "99999999-8888-4777-8666-555544443333",
    "encryptionEnabled": true
  }
}
```

### Error Responses
- `403` `missing_permission`: Caller lacks `MANAGE_SPACE` when enabling encryption.
- `403` `not_space_owner`: Non-owner attempted to disable encryption (`enabled: false`).
- `404` `space_not_found`: Space does not exist.
