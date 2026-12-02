# Create Space from Template (`POST /spaces/from-template`)

Creates a new space pre-populated with preset categories, text/announcement/voice channels, and role hierarchies.

---

## Route Overview
- **Method**: `POST`
- **Path**: `/spaces/from-template`
- **Authentication**: `Bearer <accessToken>` (`spaces` audience)

---

## Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `templateId` | `"gaming" \| "community" \| "study" \| "team"` | Yes | Static template preset |
| `name` | `string` | Yes | Space name (`2..100` chars) |
| `description` | `string \| null` | No | Overrides default template description |
| `visibility` | `"public" \| "unlisted" \| "private"` | No | Default `"unlisted"` |

### Preset Configurations
- **gaming**: `#general`, `#announcements` (announcement), `#clips`, `#memes`, voice (`General`, `Gaming 1`, `Gaming 2`), roles (`@everyone`, `@moderator`, `@admin`)
- **community**: `#general`, `#introductions`, `#announcements` (announcement), `#random`, voice (`Community`), roles (`@everyone`, `@contributor`, `@moderator`)
- **study**: `#general`, `#resources`, `#questions`, voice (`Study`), roles (`@everyone`, `@mentor`)
- **team**: `#general`, `#announcements` (announcement), `#standup`, voice (`Team`), roles (`@everyone`, `@lead`)

## Response (`201 Created`)
Returns `{ space, categories, channels, roles, myPermissions }`.
