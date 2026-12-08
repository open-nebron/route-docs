# Bot OAuth2 Flow (`GET /oauth2/authorize`, `POST /oauth2/token`)

OAuth2 authorization URL builder and token exchange endpoints exposed by `bot-gateway` (Port `4009`).

---

## 1. Build Authorization URL (`GET /oauth2/authorize`)

### Query Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `client_id` | string | Required | Bot ObjectId |
| `scope` | string | `bot applications.commands` | Space- or `+`-delimited scopes |
| `permissions` | string | `"0"` | Serialized BigInt permission bitfield |
| `redirect_uri` | url | `${WEB_PUBLIC_URL}/bots/callback` | Callback redirect URI |
| `target_id` | string | Optional | Preselected Space or User ID |
| `target_type` | `"space" \| "user"` | Optional | Install target type |

Generates a 10-minute single-use `code` stored hashed (`SHA-256`) in MongoDB (`bot_oauth_codes`).

### Response (`200 OK`)
```json
{
  "authorizeUrl": "http://localhost:3001/oauth2/authorize?client_id=...&scope=bot+applications.commands&permissions=2048&redirect_uri=...",
  "client_id": "67...",
  "scope": "bot applications.commands",
  "permissions": "2048",
  "redirect_uri": "http://localhost:3000/bots/callback",
  "code": "<one-time-auth-code>",
  "bot": { "...": "..." }
}
```

### Error Cases
- `404` (`bot_not_found`): Invalid or missing `client_id`.
- `400` (`invalid_permissions`): Unparseable BigInt `permissions`.

---

## 2. Exchange Token (`POST /oauth2/token`)

### Request Body
```json
{
  "grant_type": "authorization_code",
  "client_id": "67...",
  "client_secret": "<optional-for-auth-code-required-for-client_credentials>",
  "code": "<one-time-auth-code>",
  "redirect_uri": "http://localhost:3000/bots/callback"
}
```
Supported `grant_type` values: `"authorization_code"` (default) and `"client_credentials"`.

### Response (`200 OK`)
Issues a fresh `botToken`, updates `tokenHash` in `bots`, and returns:
```json
{
  "token_type": "Bearer",
  "access_token": "<bot_token>",
  "bot_token": "<bot_token>",
  "scope": "bot applications.commands",
  "bot": { "...": "..." }
}
```
