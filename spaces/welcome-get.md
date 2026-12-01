# Get Welcome Screen (`GET /spaces/:id/welcome`)

Fetches the space's onboarding welcome screen configuration along with the channel list used to render featured channel cards.

- **Method**: `GET`
- **Path**: `/spaces/:id/welcome`
- **Service**: `spaces-service` (`4005`)
- **Authentication**: `Bearer <accessToken>` (`spaces` audience)
- **Permissions**: Caller must be a member of `:id`.

## Response (`200 OK`)
```json
{
  "welcomeScreen": {
    "enabled": true,
    "title": "Welcome to Nebron!",
    "description": "Pick a channel to get started.",
    "channels": ["65f0..."],
    "questions": ["What are you building?"]
  },
  "channels": [ ... ]
}
```
- **Errors**: `403 not_a_member`, `404 space_not_found`
