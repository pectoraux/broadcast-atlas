# AI Architecture

## AI gateway

All model calls pass through a provider-neutral gateway. Provider routing may use OpenRouter or an equivalent abstraction, but the core domain must not depend on a single provider.

## AI workloads

| Workload | Example |
|---|---|
| Metadata extraction | identify station/channel/programme details |
| Classification | language, genre, topic |
| Semantic indexing | embeddings and retrieval |
| Recommendation support | candidate similarity/features |
| Programme understanding | now-playing/context enrichment |
| Search | natural-language search interpretation |
| Moderation | metadata/user/content safety |
| Stream diagnostics | detect silence, repetition, broken source |
| Rights analysis | extract candidate facts from contracts for human review |

## AI execution rules

- AI output is not authoritative rights truth.
- AI output is persisted with model/provider/configuration provenance where material.
- Critical decisions such as playback authorization require deterministic rules/data, not free-form model output.
- Model providers can be changed without rewriting the domain modules.
- Different models may be selected for latency, reasoning, extraction, vision/audio, or cost.

## Multi-agent pattern

A future enrichment pipeline may use specialized agents:

```text
Discovery Agent
   -> Identity Agent
   -> Geo/Language Agent
   -> Programme Agent
   -> Stream Health Agent
   -> Rights Evidence Agent
   -> Reconciliation Agent
```

Agents submit proposals/evidence; deterministic domain services persist authoritative state.
