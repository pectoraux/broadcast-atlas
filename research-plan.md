# Research and Feasibility Plan

## Gate R1 — Authorized radio sources

**Question:** Can we obtain a sufficiently broad initial radio catalog and reliable authorized streams without coupling to one vendor?

**Evidence:** sample corpus by region; stream uptime; provenance quality; metadata completeness; licensing/source terms review.

**Pass:** sufficient seed coverage and at least two viable source acquisition strategies.

## Gate R2 — Recommendation quality

**Question:** Can global personalization produce useful diversity without country silos?

**Evidence:** offline ranking evaluation + interactive prototype + cold-start experiments.

**Pass:** recommendation signals measurably improve qualified plays over non-personalized baselines without unacceptable source/geographic concentration.

## Gate R3 — TV playback

**Question:** Can at least one licensed/authorized linear TV feed be integrated end-to-end, including protected playback if required?

**Evidence:** signed/official source, playback session, device matrix, DRM validation where relevant.

**Pass:** a complete authorized stream path works on web and the first target mobile stack.

## Gate R4 — Rights/availability engine

**Question:** Can rights constraints be represented and evaluated deterministically enough for production?

**Evidence:** test matrix covering territory, time, platform, entitlement, expiry and denial states.

**Pass:** zero known bypasses in the acceptance test set and complete audit trace for decisions.

## Gate R5 — Remote RF

**Question:** Can third-party receivers be made discoverable and safely leased/tuned with acceptable latency and coverage?

**Evidence:** one receiver integration, lease model, failure/reconnect behavior, abuse tests.

**Pass:** repeatable tune/play/release cycle under realistic network conditions.

## Gate R6 — Authorized subscription integration

**Question:** Will providers expose sufficiently useful entitlement/authorization mechanisms to support the marketplace concept?

**Evidence:** partner documentation/contracts or a signed pilot.

**Pass:** at least one provider supports an official entitlement/playback mechanism compatible with the architecture.

## Explicit non-goals for gates

- Do not attempt to validate the business through unauthorized premium redistribution.
- Do not treat scraped stream URLs as legal clearance.
- Do not commit the core architecture to a single streaming/AI/provider vendor before evidence.
