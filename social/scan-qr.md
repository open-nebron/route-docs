# Profile QR Sharing & Camera Scanning Behavior

End-to-end client behavior for generating, downloading, sharing, and scanning Nebron profile QR codes.

---

## Components & Pages

- **QR Share Dialog** (`components/social/profile-qr-dialog.tsx`)
  - Accessible via the **"Share profile"** button in:
    - Own profile header (`/profile`)
    - Public and private user profile headers (`/[username]`)
    - User Popover action row (`components/users/user-popover.tsx`)
  - Displays the user's `512px` QR code image fetched from `/api/core/users/:userId/qr?size=512` with the user's avatar centered cleanly.
  - Actions:
    - **Copy link**: copies `{origin}/{username}` (or `{origin}/u/{userId}` for private accounts).
    - **Download QR**: downloads the PNG image as `{username}-nebron-qr.png`.
    - **Share via device**: shown when `navigator.share` is available in the browser.

- **QR Scanner Page** (`app/(app)/scan/page.tsx`)
  - Linked from the main sidebar navigation (**"Scan QR"** → `/scan`).
  - Uses `html5-qrcode` to access the device camera (rear-facing preference `{ facingMode: "environment" }`) and also supports uploading an exported QR PNG image (`Upload QR image`).
  - Decoded URL validation (`parseNebronProfileQrUrl`):
    - Accepts `/{username}`, `/u/{userId}`, and `/users/{userId}` URLs matching `nebron.com`, `www.nebron.com`, `*.nebron.com`, `localhost`, `127.0.0.1`, `*.trycloudflare.com`, or the active browser origin.
    - Rejects reserved app paths, non-HTTP(S) schemes, and untrusted external hosts, displaying `"Not a Nebron code"`.
  - Valid scans navigate directly to the matched profile route; `/u/:userId` resolves cleanly via the user-by-ID route and enforces private-account lock rules ([Privacy Model](./privacy-model.md)).
