# Domain Model

## Core entities

### User
Identity, account status, preferences, privacy settings.

### PreferenceProfile
Explicit preferences and derived signals used for candidate generation/ranking.

### MediaObject
Canonical identity for a discoverable live/replay media object. Types include `RADIO_STATION`, `TV_CHANNEL`, `PROGRAMME`, and future `EVENT`/`REPLAY`.

### Broadcaster
Organization or person responsible for one or more media services.

### BroadcastService
A radio station or television service relationship owned by a broadcaster.

### Place
Country, region, city, locality, coordinates, and hierarchy.

### Tag
Canonical metadata label. Place tags are a specialized tag family.

### StreamSource
A playable source reference with protocol, source provenance, health, rights references, and supported platforms.

### Programme
Scheduled or currently airing programme with time bounds where known.

### ScheduleEntry
Programme placement on a broadcast service.

### RightGrant
Machine-readable rights/provenance information with scope, territory, platform, start/end dates, and source document/contract reference.

### AvailabilityRule
Computed rule describing whether a stream/content may be played in a context.

### Entitlement
A user's authorized right to access a provider/package/seat/resource.

### ProviderProduct
External subscription/package/product exposed by an authorized provider.

### PlaybackSession
Short-lived server-issued session binding a user, media source, availability decision and client/device context.

### ReceiverNode
Physical/virtual receiver registered in the network.

### ReceiverCapability
Bands, ranges, modulation/demodulation modes, audio output, control capabilities.

### ReceiverLease
Time-bounded ownership of a receiver tuning session.

### RecommendationEvent
Observed user interaction with a media candidate: impression, play, duration, completion, skip, like, dislike, follow, search click, tag click, etc.

### RecommendationDecision
Auditable derived result describing candidate source, ranking version, eligibility filters, and broad reason codes.

## Core relationships

```text
User -> PreferenceProfile
User -> RecommendationEvent
User -> Follow -> MediaObject/Broadcaster/Programme/Tag/Place

Broadcaster -> BroadcastService
BroadcastService -> MediaObject
MediaObject -> Tag
MediaObject -> Place (via place associations)
MediaObject -> StreamSource
BroadcastService -> ScheduleEntry -> Programme
StreamSource -> RightGrant
RightGrant -> AvailabilityRule
User -> Entitlement -> ProviderProduct
PlaybackSession -> MediaObject + StreamSource + AvailabilityRule + Entitlement?
ReceiverNode -> ReceiverCapability
ReceiverNode -> ReceiverLease
ReceiverLease -> StreamSource (virtual/derived)
```
