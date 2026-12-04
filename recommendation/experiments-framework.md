# A/B Testing Framework Architecture

## Deterministic Bucketing (`src/modules/experiments/bucket.ts`)
Users are assigned deterministically without sticky storage:
```
hash = sha256(experiment.key + ":" + userId)
bucket = parseInt(hash.slice(0, 8), 16) % 100
```
Stopped or draft experiments automatically route all users back to `control`.

## Feed Integration
- Active running experiments override `mmrLambda`, `epsilon`, `blendWeights`, and `cacheTtlSeconds`.
- Feed exposures are written to Redis stream `rec:exposures` tagged with `experimentKey` and `variantKey`, and exposed via HTTP response header `X-Rec-Variant`.

## Hourly Metrics Rollup (`src/jobs/experiment-rollup.ts`)
Consumes `rec:exposures` into MongoDB `experiment_exposures` (90-day TTL), joins post-exposure `user_interactions`, and upserts daily metrics per variant into `experiment_metrics`. Can also be triggered manually via `POST /admin/jobs/run` (`{ "job": "experiment_rollup" }`).
