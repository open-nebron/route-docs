# Set or Remove Profile Location (`POST /location/profile`, `DELETE /location/profile`)

Configures or hides the authenticated user's opt-in profile location. All coordinates are rounded to 3 decimal places (~100m precision) before persistence.

---

## Route Overview

- **Methods**: `POST`, `DELETE`
- **Path**: `/location/profile`
- **Authentication**: Bearer JWT required
- **Rate Limit**: `10` requests / minute per user (`ratelimit:location_profile`)
- **Service**: `core-api` (Port: `4002`)

---

## Request (`POST /location/profile`)

### JSON Body
| Field | Type | Required | Description |
|---|---|---|---|
| `lat` | number | Yes | Latitude (`-90` to `90`); rounded to 3 decimal places |
| `lng` | number | Yes | Longitude (`-180` to `180`); rounded to 3 decimal places |
| `city` | string \| null | No | City label (max 120 chars). Reverse-geocoded via Mapbox if omitted and `MAPBOX_ACCESS_TOKEN` is set |
| `country` | string \| null | No | Country label (max 120 chars). Reverse-geocoded via Mapbox if omitted and `MAPBOX_ACCESS_TOKEN` is set |

---

## Responses

### `POST` — `200 OK`
```json
{
  "location": {
    "userId": "uuid",
    "lat": 37.775,
    "lng": -122.419,
    "city": "San Francisco",
    "country": "United States",
    "visible": true,
    "updatedAt": "2026-12-02T15:00:00.000Z"
  }
}
```

### `DELETE /location/profile` — `204 No Content`
Marks `visible: false`, clears `city` and `country`, and emits `core.location.profile_updated`.

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | Latitude/longitude out of range or invalid body |
| `401` | `unauthorized` | Missing or invalid JWT |
| `429` | `rate_limit_exceeded` | User exceeded `10` requests / minute |
