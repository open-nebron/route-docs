# Remove User Verification (`DELETE /admin/users/:userId/verified`)

Revokes verification status from a user profile (`verified: false`, clearing `verifiedAt`, `verifiedBy`, and `verificationCategory`), emits `core.user.unverified` and `core.profile.updated`, and sends a best-effort email notification.

---

## Route Overview

- **Method**: `DELETE`
- **Path**: `/admin/users/:userId/verified`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience `"core"`, `admin` role required)
- **Rate Limit**: Default Fastify threshold
- **Service**: `core-api` (Port: `4002`)

---

## Request

### Headers
| Header | Value | Required | Description |
|---|---|---|---|
| `Authorization` | `Bearer <ACCESS_TOKEN>` | Yes | Admin RS256 JWT access token issued by `auth-service` |

### Path Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `userId` | `string` | Yes | Target user ID |

### Body Parameters
None.

---

## Response

### 204 No Content
Verification badge removed from the user's profile.

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `403` | `forbidden` | Caller does not hold admin privileges |
| `404` | `profile_not_found` | Target user profile does not exist |

---

## Curl Example

```bash
curl -i -X DELETE http://localhost:4002/admin/users/6b0ba73a722686b4a2cff69f/verified \
  -H "Authorization: Bearer <ADMIN_ACCESS_TOKEN>"
```

Expected response: `HTTP/1.1 204 No Content`.

---

## Related Endpoints

- [Approve Verification Request](./verification-request-approve.md)
- [List Verification Requests](./verification-requests-list.md)
