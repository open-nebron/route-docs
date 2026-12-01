# List Channel Threads (`GET /conversations/:id/threads`)

Lists threads within a space channel ordered by `lastMessageAt` DESC.

- **Method**: `GET`
- **Path**: `/conversations/:id/threads`
- **Service**: `chat-service` (`4003`)
- **Authentication**: `Bearer <accessToken>` (`chat` audience)
- **Permissions**: Requires `VIEW_CHANNEL` and `READ_MESSAGE_HISTORY`.

## Query Parameters
| Parameter | Type | Default | Description |
|---|---|---|---|
| `includeArchived` | `boolean` | `false` | Include archived threads when `true` |

## Response (`200 OK`)
`{ "threads": [ ... ] }` where each entry includes participant profile summaries, `messageCount`, `archivedAt`, and `starterMessage` preview.
