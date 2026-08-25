# Work Items

## Phase 0 — architecture/research gates

### BA-001 — Domain and persistence foundation
Establish canonical entities, PostgreSQL schema, module boundaries, migrations, seed/reference data model, and audit foundation.

### BA-002 — Stream-source discovery feasibility
Evaluate authorized source discovery options and build a bounded ingestion/normalization proof. Must distinguish source existence from redistribution rights.

### BA-003 — Radio playback vertical slice
Deliver global search -> station -> availability -> playback for authorized internet radio.

### BA-004 — Recommendation vertical slice
Deliver event capture, user preference profile, candidate generation, ranking contract, explanations/telemetry, and For You feed.

### BA-005 — Geography/tag discovery
Deliver country/city/language/place tags and tag feeds without changing canonical media identity.

### BA-006 — Programme/now-playing enrichment
Ingest and normalize current/next programme metadata where sources exist.

### BA-007 — TV playback feasibility
Prove one authorized linear TV source including HLS/DASH and protected playback requirements where applicable.

### BA-008 — Search and catalog
Deliver global search across media, broadcasters, programmes, tags, and places.

## Phase 1 — core product

### BA-009 — Global Home / For You
Personalized global live-media home experience.

### BA-010 — Live Now
Global live-now feed with ranking and freshness guarantees.

### BA-011 — Follow graph
Follow/unfollow broadcasters, stations, channels, programmes, topics, and places.

### BA-012 — Broadcaster profiles
Canonical broadcaster/station/channel pages and relationships.

### BA-013 — Radio robustness
Stream health, fallback source selection, silence/error detection, and graceful failure.

### BA-014 — TV catalog/EPG
Channel catalog, now/next, EPG and playback eligibility projection.

## Phase 2 — receiver network

### BA-015 — Receiver adapter contract
Generic remote receiver contract and lifecycle.

### BA-016 — First RF receiver integration
One concrete receiver integration and end-to-end tune/play feasibility.

### BA-017 — Receiver discovery/coverage
Map available receivers and route requests to eligible nodes.

## Phase 3 — authorized access

### BA-018 — Provider entitlement adapter
Provider-neutral entitlement API, package/seat/concurrency model.

### BA-019 — First authorized provider integration
One provider integration using official entitlement/API mechanisms.

### BA-020 — Marketplace/billing
Atlas billing, commissions, invoices, refunds, and provider settlement where contracts allow.

## Phase 4 — intelligence and scale

### BA-021 — Semantic recommendation
Embedding/semantic candidate generation and multimodal metadata features.

### BA-022 — AI metadata enrichment
Programme classification, language/topic/genre normalization and source reconciliation.

### BA-023 — Rights graph
Territory/platform/time/provider rights model and expiry automation.

### BA-024 — Mobile clients
Android/iOS clients against frozen API contracts.

### BA-025 — TV/device clients
Android TV/Google TV/Apple TV/web-TV class interfaces.

## Phase-gate principle

No work item depending on an unresolved architecture or legal/rights feasibility question is eligible for implementation. Research work items produce evidence and may trigger Architecture Change Requests if a frozen invariant must change.
