# Archive Thread (`POST /threads/:threadId/archive`)

Marks a thread as archived, preventing new messages (`403 thread_archived`) until unarchived. A 15-minute background job also auto-archives inactive threads after `autoArchiveMinutes`.

- **Method**: `POST`
- **Path**: `/threads/:threadId/archive`
- **Service**: `chat-service` (`4003`)
- **Authentication**: `Bearer <accessToken>` (`chat` audience)
- **Permissions**: Caller must be the thread creator (`createdBy`) or have `MANAGE_MESSAGES` in the channel.

## Response (`200 OK`)
`{ "thread": { ... } }` with non-null `archivedAt` timestamp. Emits WebSocket `thread.updated`.

- **Errors**: `403 missing_permission`, `404 thread_not_found`
