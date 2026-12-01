# Update Channel (`PATCH /spaces/:id/channels/:chId`)

Updates channel metadata (`name`, `topic`, `categoryId`, `position`, `slowModeSeconds`) and/or role/member `permissionOverrides`.

- **Method**: `PATCH`
- **Path**: `/spaces/:id/channels/:chId`
- **Service**: `spaces-service` (`4005`)
- **Authentication**: `Bearer <accessToken>` (`spaces` audience)
- **Permissions**: Metadata fields require `MANAGE_CHANNELS`; `permissionOverrides` allows `MANAGE_CHANNELS` or `MANAGE_ROLES`.

## Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `name` | `string` | No | `1–100` chars |
| `topic` | `string \| null` | No | Max `500` chars |
| `categoryId` | `string \| null` | No | Target category ObjectId |
| `position` | `number` | No | `0–1000` |
| `slowModeSeconds` | `number` | No | Per-user message cooldown (`0–21600`, max `6` hours). Invalidates Redis channel config cache (`space:ch_cfg:{spaceId}:{channelId}`). |
| `permissionOverrides` | `Array<{ targetType, targetId, allow, deny }>` | No | Max `100` overrides |

## Response (`200 OK`)
`{ "channel": { "id", "spaceId", "categoryId", "kind", "name", "topic", "position", "slowModeSeconds", "conversationId", "permissionOverrides", "createdAt", "updatedAt" } }`

Note: Non-voice message endpoints also enforce `slowModeSeconds` in `chat-service`, returning HTTP `429` `{ "error": { "code": "slow_mode", "message": "...", "retryAfterSeconds": N } }`.
