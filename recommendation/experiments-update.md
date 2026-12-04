# Update Recommendation Experiment Status

Starts a draft experiment or stops a running experiment. Stopped experiments cannot be restarted.

## Endpoint
`PATCH /admin/experiments/:key` (proxied via `PATCH /api/admin/recommendations/experiments/:key`)

## Request Body
```json
{
  "status": "stopped"
}
```

## Side Effects
- Stopping sets `stoppedAt = now` and routes all users back to `control`.
- Invalidates cached feeds (`feed:*`) so new variant assignments take effect immediately.
