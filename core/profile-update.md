# Get & Update Authenticated Profile (`GET /me`, `PATCH /me`)

Retrieve or update the authenticated user's profile fields, preferences, privacy flag, and Creator Studio opt-in setting.

---

## Route Overview

- **Methods**: `GET`, `PATCH`
- **Path**: `/me`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience must include `"core"`)
- **Service**: `core-api` (Port: `4002`)

---

## Request (`PATCH /me`)

All fields are optional, but at least one field must be provided.

| Field | Type | Constraints | Description |
|---|---|---|---|
| `name` | `string` | `1..80` chars | Display name |
| `dateOfBirth` | `string` | `YYYY-MM-DD` | Date of birth |
| `about` | `string` | max `2000` chars | About text |
| `bio` | `string` | max `300` chars | Profile bio |
| `link` | `string \| null` | max `200` chars | External profile URL |
| `language` | `string` | Supported ISO code | Preferred UI/translation language |
| `theme` | `string` | `"light" \| "dark" \| "system"` | UI theme |
| `messageRequestPolicy` | `string` | `"everyone" \| "known" \| "nobody"` | Direct message request rule |
| `isPrivate` | `boolean` | boolean | Private account mode toggle |
| `enableCreatorStudio` | `boolean` | boolean | Opt-in toggle for Creator Studio (`/analytics/me/*` & sidebar entry). Defaults to `false` for all new and existing accounts. Preserved when switching to private, though access remains blocked while `isPrivate: true`. |

---

## Response (`200 OK`)

```json
{
  "userId": "6b05362ddd26fca126a41671",
  "username": "creator_one",
  "name": "Creator One",
  "dateOfBirth": null,
  "about": null,
  "bio": null,
  "link": null,
  "language": "en",
  "theme": "system",
  "messageRequestPolicy": "known",
  "avatarUrl": null,
  "bannerUrl": null,
  "verified": false,
  "verifiedAt": null,
  "verificationCategory": null,
  "isPrivate": false,
  "enableCreatorStudio": false,
  "followerCount": 0,
  "followingCount": 0,
  "postCount": 0,
  "createdAt": "2026-12-01T00:00:00.000Z",
  "updatedAt": "2026-12-06T00:00:00.000Z"
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | Unknown property, invalid format, or empty PATCH body |
| `401` | `invalid_token` | Missing, expired, or invalid JWT |
| `404` | `profile_not_found` | Profile document missing |
