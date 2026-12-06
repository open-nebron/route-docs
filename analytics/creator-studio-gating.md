# Creator Studio Gating & Privacy Collection Rules

Behavioral rules governing access to creator analytics endpoints (`/analytics/me/*`, `/analytics/live`), UI routes (`/analytics/*`), analytics beacon collection, and daily rollups.

---

## Server Access Enforcement (`requireCreatorStudio`)

All creator-facing analytics query, export, and report-schedule routes (`/analytics/me/*` and `/analytics/live`) execute `requireCreatorStudio` after `authenticateRequest`:

| Account State | HTTP Status | Error Code |
|---|---|---|
| `profile.isPrivate === true` | `403` | `private_account_no_analytics` |
| `profile.isPrivate === false` and `!profile.enableCreatorStudio` | `403` | `creator_studio_disabled` |
| `profile.isPrivate === false` and `profile.enableCreatorStudio === true` | Allowed (`200`/`201`) | — |

Platform admin routes under `/admin/analytics/*` remain strictly scoped to admins and are unaffected by `enableCreatorStudio`.

---

## Data Collection & Rollup Rules

- **Public accounts (`isPrivate: false`)**:
  - Impressions (`POST /analytics/impression`), watch views (`POST /analytics/view-start`), and profile visits (`POST /analytics/profile-visit`) are **always collected**, even when `enableCreatorStudio` is `false`, so historical metrics are immediately available if the user enables Creator Studio later.
  - Follow attribution (`follow_sources` via `X-Follow-Source` on `POST /users/:userId/follow`) is recorded only when `!isPrivate && enableCreatorStudio`.
- **Private accounts (`isPrivate: true`)**:
  - Impression, view-start, and profile-visit beacons skip persistence (`recordImpression` / `recordProfileVisit` return no-op `204`; `view-start` returns `{ viewId: "" }`).
  - Follow attribution (`follow_sources`) skips persistence.
- **Daily rollup (`creator_daily_stats`)**:
  - Skips any creator profile where `isPrivate === true` or `enableCreatorStudio !== true`.
  - Existing pre-gating historical analytics documents are never deleted.

---

## Web Route & Sidebar Gating

- Sidebar `"Creator Studio"` link (and account menu `"Analytics"` link) renders only when `profile?.enableCreatorStudio === true && profile?.isPrivate !== true`.
- Direct navigation to `/analytics` or any `/analytics/*` sub-route (`app/(app)/analytics/layout.tsx`) redirects back to `/` with a toast (`"Enable Creator Studio in settings to access analytics."` or `"Creator Studio requires a public profile."`).
