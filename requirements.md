# Requirements and Acceptance Criteria

## Product requirements

| ID | Requirement | Priority |
|---|---|---|
| PROD-001 | User can open a global personalized home feed without selecting a country. | P0 |
| PROD-002 | User can discover live radio and TV through search, recommendations, categories, and tags. | P0 |
| PROD-003 | Media objects can carry place tags such as country, region, city, language, and coordinates. | P0 |
| PROD-004 | Clicking a place tag produces a place-focused feed without changing the global identity of the media graph. | P0 |
| PROD-005 | User can play an authorized live radio stream. | P0 |
| PROD-006 | User can play an authorized live TV stream. | P1 |
| PROD-007 | User can see current/next programme information when supplied by a trusted source. | P1 |
| PROD-008 | User can follow broadcasters, stations, channels, programmes, topics, and places. | P1 |
| PROD-009 | Recommendation ranking adapts to explicit and observed preferences. | P0 |
| PROD-010 | User can search globally across media, broadcaster, programme, place, and tags. | P0 |
| PROD-011 | User can distinguish live content from recorded/replay content. | P0 |
| PROD-012 | Playback availability is evaluated before session issuance. | P0 |
| PROD-013 | The system preserves source provenance for catalog and stream records. | P0 |
| PROD-014 | Unauthorized premium subscription sharing is not a supported mechanism. | P0 |
| PROD-015 | Authorized provider entitlement integrations can grant playback without sharing provider credentials. | P2 |
| PROD-016 | Remote RF receiver access can be added without changing the core media model. | P1 |
| PROD-017 | Clients are provider-neutral and can be implemented across web, Android, iOS, and TV platforms. | P0 |

## Platform requirements

| ID | Requirement | Priority |
|---|---|---|
| PLAT-001 | Backend is modular with explicit module boundaries. | P0 |
| PLAT-002 | PostgreSQL is authoritative persistence. | P0 |
| PLAT-003 | Long-running work executes asynchronously through workers. | P0 |
| PLAT-004 | All external provider integrations use adapter contracts. | P0 |
| PLAT-005 | Secrets are isolated from ordinary domain data. | P0 |
| PLAT-006 | Every meaningful execution has a traceable correlation ID. | P0 |

## Acceptance criteria

- PROD-AC-001: A new user can reach a personalized global feed without choosing a country.
- PROD-AC-002: Two users with different preferences receive observably different candidate rankings from the same eligible corpus.
- PROD-AC-003: A media item can have multiple geographic tags and remains globally discoverable.
- PROD-AC-004: Clicking a city tag returns a city-focused feed without changing the canonical media identity.
- PROD-AC-005: An authorized radio stream can be resolved to a playable client session.
- PROD-AC-006: An unauthorized stream cannot receive a playback session even if its URL is known.
- PROD-AC-007: TV playback honors the authorized protected playback path where DRM is required.
- PROD-AC-008: Recommendation decisions expose auditable reason/features suitable for debugging without exposing private model internals.
- PROD-AC-009: Removing a stream source does not delete the canonical broadcaster/media record.
- PROD-AC-010: The same broadcaster can expose multiple radio stations and TV channels.
- PROD-AC-011: Provider credentials never appear in client payloads or ordinary domain records.
- PROD-AC-012: An entitlement can be linked to a provider grant without storing a provider password.
- PROD-AC-013: A receiver adapter can be registered, health-checked, leased, tuned, and released without changing media schemas.
- PROD-AC-014: All rights/availability decisions are audit-traceable.
- PLAT-AC-001: Cross-module calls use declared interfaces.
- PLAT-AC-002: PostgreSQL recovery can reconstruct authoritative application state without Redis.
- PLAT-AC-003: Provider-specific types do not leak into core domain modules.
- PLAT-AC-004: Secrets are accessed through the secret boundary.
