# Broadcast Atlas Architecture

**Version:** 1.0  
**Status:** FROZEN

## 1. Purpose

Broadcast Atlas is a personalized, borderless live-media platform for discovering and playing radio and television broadcasts from around the world. It also provides a rights-aware availability layer and, later, authorized subscription/entitlement integrations.

## 2. System context

```text
                           USER
                            |
                            v
                    Broadcast Atlas Apps
                  Web / Android / iOS / TV
                            |
                            v
                     Application API
                            |
        +-------------------+--------------------+
        |                   |                    |
        v                   v                    v
   Media Graph        Recommendation        Identity/Profile
        |                   |                    |
        +---------+---------+--------------------+
                  |
                  v
          Availability/Entitlement
                  |
        +---------+----------+----------------+
        |                    |                |
        v                    v                v
   Stream Adapters      Rights Sources   Provider APIs
        |                                     |
        +------------------+------------------+
                           |
                           v
                       Playback

Optional receiver path:
Broadcast Atlas -> Receiver Adapter -> Physical RF receiver -> tuned signal/audio
```

## 3. Client architecture

The default product experience is a personalized feed. Clients must not require country selection before discovery.

Primary surfaces:

- Home / For You
- Live Now
- Search
- Following
- topic/tag feeds
- place/tag feeds
- radio player
- TV player
- broadcaster/channel profiles
- programme pages
- subscription/entitlement availability pages

Country, city, language, genre, broadcaster, event, programme, and other labels are metadata that can become feed filters or clickable tags.

## 4. Backend architecture

Start as a modular monolith with background workers. Preserve domain boundaries so extraction into services remains possible.

Frozen modules:

```text
/auth
/users
/profiles
/media
/places
/broadcasters
/catalog
/streams
/programming
/availability
/rights
/entitlements
/recommendation
/playback
/receivers
/search
/ai
/billing
/notifications
/moderation
/audit
```

### Module ownership

| Module | Responsibility |
|---|---|
| `/auth` | authentication, sessions, account security |
| `/users` | user identity, preferences, follows |
| `/profiles` | explicit/learned preference profile |
| `/media` | canonical media objects and media relationships |
| `/places` | countries, regions, cities, coordinates, coverage |
| `/broadcasters` | broadcaster/station/channel identity and profiles |
| `/catalog` | discovery indexes, tags, categories, search projections |
| `/streams` | stream sources and health metadata |
| `/programming` | live programme schedules, now/next, EPG |
| `/availability` | request-time playback eligibility projection |
| `/rights` | rights grants, restrictions, provenance, expiry |
| `/entitlements` | authorized access, packages, seats, provider grants |
| `/recommendation` | candidate generation, ranking, personalization |
| `/playback` | playback session issuance and client playback contracts |
| `/receivers` | remote RF receiver registration and control abstraction |
| `/search` | full-text, semantic and faceted search |
| `/ai` | provider-neutral AI gateway and AI execution orchestration |
| `/billing` | Atlas billing and provider/marketplace transactions |
| `/notifications` | push/email/in-app notification boundary |
| `/moderation` | content/metadata/user abuse controls |
| `/audit` | append-oriented audit trail |

## 5. Storage

PostgreSQL is authoritative application state. Redis is transient coordination/cache/queue infrastructure. Object storage holds large/immutable artifacts. Search indexes are derived and rebuildable.

## 6. External adapter boundaries

The platform must not be architecturally coupled to a single provider for:

- AI/LLM
- recommendation embeddings/model hosting
- authentication
- stream discovery
- stream delivery
- broadcast metadata
- EPG
- rights data
- billing
- subscription/entitlement
- remote receivers
- CDN/media packaging

Adapters normalize external capabilities into internal contracts.

## 7. Playback model

Playback is issued by `/playback` only after availability evaluation.

Supported source classes:

1. authorized internet stream
2. authorized on-demand/replay source where rights permit
3. authorized partner feed
4. remote receiver session

The client never receives provider credentials. For protected video the client receives a provider/platform playback configuration compatible with the authorized DRM path.

## 8. Recommendation model

Recommendation is the default discovery engine, not an afterthought.

Candidate sources:

- followed broadcasters/stations/channels
- recently consumed media
- similar media
- preferred languages
- preferred genres/topics
- places/tags interacted with
- live popularity
- programme relevance
- time-of-day patterns
- explicit preference controls
- exploration candidates from underrepresented places/providers

Country must not be a default hard filter unless the user or a rights rule explicitly requires it.

## 9. AI model

AI assists with:

- metadata normalization
- programme identification
- language/topic/genre classification
- recommendation features
- semantic search
- summarization where permitted
- content safety/moderation
- source verification
- stream diagnostics
- rights-document extraction for human review
- provider/model routing

AI does not own authoritative rights, entitlement, billing, or workflow state.

## 10. Remote receiver architecture

Receiver access is an adapter-based extension, not a prerequisite for the internet-stream MVP.

A receiver node exposes:

- location
- supported bands/modes
- current availability
- tuner capabilities
- audio output contract
- control protocol
- capacity/lease status
- health

Atlas controls the receiver through `/receivers`; it does not assume a specific SDR vendor/protocol.

## 11. Entitlement architecture

The platform may integrate authorized provider capabilities through provider APIs/SDKs/contracts.

The platform must not require:

- storage of third-party consumer passwords
- password sharing
- DRM circumvention
- proxying unauthorized premium streams
- bypassing territorial/concurrency restrictions

A provider can expose products such as seats, packages, simultaneous streams, or partner entitlements. Atlas represents the granted entitlement and asks the provider to authorize playback.

## 12. Observability

Every meaningful request, recommendation decision, playback session, entitlement decision, stream health check, receiver lease and AI execution receives a traceable execution identifier.

## 13. Architectural evolution

Frozen architecture version 1.0 defines interfaces and invariants, not a particular vendor. Provider/candidate choices may be proven through bounded feasibility work items. If a change crosses a frozen boundary or alters an invariant, use an Architecture Change Request.
