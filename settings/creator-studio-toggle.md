# Creator Studio Settings Toggle (`/settings/creator-studio`)

Client UX and persistence behavior for opting into Creator Studio analytics.

---

## Settings UI (`/settings/creator-studio`)

- **Navigation**: Listed under **Creator Studio** in desktop (`SettingsSidebar`) and mobile (`SettingsNavMobile`) settings navigation.
- **Toggle (`Enable Creator Studio`)**:
  - Defaults to **OFF** (`profile.enableCreatorStudio === false`) for all accounts.
  - Updates `PATCH /api/core/me` (`{ enableCreatorStudio: boolean }`) with optimistic React Query cache updates on `PROFILE_QUERY_KEY` (`['profile', 'me']`) so sidebar visibility updates immediately without a page reload.
  - Enabling flips the setting on immediately.
  - Disabling prompts a confirmation dialog: *"Your analytics data will be hidden. Data continues to be collected and will reappear if you re-enable."*

---

## Private Account Auto-Disable Behavior

- When `profile.isPrivate === true`:
  - The Creator Studio toggle is disabled (`disabled`).
  - A banner displays *"Enable your public profile first — Creator Studio is only available for public accounts. Your account is currently private."* with a link to `/settings/privacy`.
  - The Creator Studio navigation link is hidden from the main sidebar and account dropdown menu.
  - Any stored `enableCreatorStudio` value is preserved so returning to a public account restores Creator Studio access cleanly.
