# Update Welcome Screen (`PATCH /spaces/:id/welcome`)

Configures the onboarding welcome screen shown to new members after joining via invite.

- **Method**: `PATCH`
- **Path**: `/spaces/:id/welcome`
- **Service**: `spaces-service` (`4005`)
- **Authentication**: `Bearer <accessToken>` (`spaces` audience)
- **Permissions**: Requires `MANAGE_SPACE` (or space owner).

## Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `enabled` | `boolean` | Yes | Toggle welcome screen |
| `title` | `string` | No | Max `120` chars |
| `description` | `string` | No | Max `1000` chars |
| `channels` | `string[]` | No | Up to `20` channel ObjectIds featured in the modal |
| `questions` | `string[]` | No | Up to `10` onboarding prompts (`1–200` chars each) |

## Response (`200 OK`)
`{ "welcomeScreen": { "enabled", "title", "description", "channels", "questions" } }`
