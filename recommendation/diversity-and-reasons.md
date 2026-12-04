# Feed Diversity (MMR) and Reason Labels

## MMR Reranking (`mmrRerank`)
After Ranking v2 scoring, `blend()` applies Maximal Marginal Relevance to balance relevance and feed variety:

```
nextItem = argmax(lambda * normalizedScore(candidate) - (1 - lambda) * maxSimilarityToSelected(candidate))
```

Pairwise similarity:
- Same author: `1.0`
- Shares at least 1 hashtag: `0.5`
- Same `contentType` created within 1 hour: `0.3`
- Otherwise: `0.0`

`lambda` defaults to `0.65` and is tunable at runtime via Redis key `rec:mmr:lambda`. MMR is applied to both `/recommendations/feed` and `/recommendations/similar-content`.

## Reason Labels (`generateReason`)
Each feed item receives a human-readable `reasonLabel`:
1. Followed author -> `"From someone you follow"`
2. Velocity percentile > 0.9 -> `"Trending now"`
3. Embedding similarity > 0.7 or `similar_interest` -> `"Because you liked similar content"`
4. Unfollowed author with affinity >= 0.45 -> `"From creators you engage with"`
5. Age < 2 hours -> `"New from the last few hours"`
6. Exploration item -> `"New to you"`
7. Fallback -> `"Popular in your network"`

## Negative Signals & Global Quality Penalty
- `content` signals (`not_interested`, `show_fewer_like_this`) hide that specific content item from the viewer's feed.
- `author` (`mute_author`) hides all content by that author; `topic` hides content matching that hashtag.
- Content with `>= 5` unique `show_fewer_like_this` signals receives a global `-0.2` penalty to `qualityScore`.
