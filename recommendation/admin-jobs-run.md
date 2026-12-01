# Recommendation Admin: Trigger Batch Job

Triggers one of the background recommendation batch jobs (`embeddings`, `affinity`, or `similarity`) immediately and asynchronously instead of waiting for the scheduled interval.

## Endpoint
`POST /admin/jobs/run`

## Authentication
`x-internal-token` matching `INTERNAL_TOKEN` (`5/min` rate limit; server-side only).

---

## Request Body
```json
{
  "job": "affinity"
}
```
- `job`: `"affinity" | "similarity" | "embeddings"`

## Response (200 OK)
Returned immediately after dispatching the background job:
```json
{
  "started": true,
  "job": "affinity"
}
```
