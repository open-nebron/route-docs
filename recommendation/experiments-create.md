# Create Recommendation Experiment

Creates a new A/B recommendation experiment (`draft` or `running`).

## Endpoint
`POST /admin/experiments` (proxied via `POST /api/admin/recommendations/experiments`)

## Authentication
Internal service token (`x-internal-token`). Next.js proxy enforces admin JWT role via `core-backend`.

## Request Body
```json
{
  "key": "feed-blend-v2",
  "name": "Lower MMR Lambda",
  "description": "Compare mmrLambda 0.5 against baseline 0.7",
  "variants": [
    { "key": "control", "weight": 50, "config": {} },
    { "key": "test", "weight": 50, "config": { "mmrLambda": 0.5 } }
  ],
  "status": "running"
}
```
- Variant `weight` values must sum to `100`.
- `key` must be unique (`409 duplicate_experiment_key` on collision).

## Responses
- **201 Created**: Serialized experiment document (`startedAt` set immediately when `status: "running"`).
- **400 Bad Request**: Validation error or weights do not sum to 100.
- **409 Conflict**: Duplicate experiment key.
