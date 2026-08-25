# Architecture Lock

**Version:** 1.0  
**Status:** FROZEN

## Immutable rules

1. The default home experience is a personalized global feed; country selection is never a required entry point.
2. Geography is represented as metadata and discovery tags, not as top-level tenancy or content silos.
3. Radio and TV share the canonical media graph.
4. Rights determine playback eligibility; rights restrictions must not silently rewrite the discovery graph.
5. `/availability` and `/entitlements` are authoritative for whether a playback session may be issued.
6. `/playback` is the only domain boundary that issues playback sessions/configuration.
7. Consumer passwords for third-party paid media providers are not stored or replayed by Atlas.
8. DRM/security controls are never bypassed by platform design.
9. AI providers are accessed through a provider-neutral gateway.
10. Stream/EPG/rights/billing/entitlement/receiver providers are accessed through adapters.
11. PostgreSQL is authoritative application state; Redis is not authoritative.
12. Derived search/recommendation indexes must be rebuildable from authoritative records.
13. All rights and entitlement decisions must be auditable.
14. All externally sourced media must retain source provenance.
15. A stream URL alone is never treated as proof of redistribution rights.
16. Remote RF reception is an optional adapter family and cannot define the core media model.
17. Workflow and implementation governance follow the WorkflowOS-derived process described in `development-workflow.md`.
18. Frozen architecture changes require an Architecture Change Request and a new immutable architecture version.

## Canonical playback decision

```text
Discovery
   -> Media exists
   -> Source exists
   -> Rights/availability evaluated
   -> Entitlement evaluated if required
   -> Playback session issued
   -> Client plays through authorized path
```
