# Create Forum Thread (`POST /conversations/:id/forum/threads`)

Creates a new topic post inside a `forum` channel by provisioning a linked thread conversation, inserting the opening message (`messageCount = 1`), and recording optional tags.

- **Method**: `POST`
- **Path**: `/conversations/:id/forum/threads`
- **Service**: `chat-service` (`4003`)
- **Authentication**: `Bearer <accessToken>` (`chat` audience)
- **Permissions**: Requires `VIEW_CHANNEL` and `SEND_MESSAGES` on a `forum` channel (`403 not_a_forum_channel` otherwise). Enforces channel slow mode (`429 slow_mode`).

## Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `title` | `string` | Yes | Post title (`1–100` chars) |
| `body` | `string` | Yes | Initial post body (`1–2000` chars) |
| `tags` | `string[]` | No | Up to `10` tags (`1–30` chars each) |

## Response (`201 Created`)
`{ "thread": { ... }, "starterMessage": { "id", "conversationId", "senderId", "body", "createdAt" } }`
