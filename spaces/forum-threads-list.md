# List Forum Threads (`GET /conversations/:id/forum/threads`)

Lists posts inside a `forum` channel sorted by `lastMessageAt` DESC, with tag filtering and pagination.

- **Method**: `GET`
- **Path**: `/conversations/:id/forum/threads`
- **Service**: `chat-service` (`4003`)
- **Authentication**: `Bearer <accessToken>` (`chat` audience)
- **Permissions**: Requires `VIEW_CHANNEL` and `READ_MESSAGE_HISTORY` on a `forum` channel (`403 not_a_forum_channel` otherwise).

## Query Parameters
| Parameter | Type | Default | Description |
|---|---|---|---|
| `tag` | `string` | — | Filter posts matching tag (case-insensitive) |
| `limit` | `number` | `20` | Max `50` |
| `offset` | `number` | `0` | Pagination offset |
| `includeArchived` | `boolean` | `false` | Include archived forum posts |

## Response (`200 OK`)
Returns `{ "threads": [...], "availableTags": [...], "total", "limit", "offset", "hasMore" }`.
