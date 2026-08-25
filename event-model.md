# Event Model

Events are immutable facts about completed domain actions. Consumers may be retried idempotently.

## Core events

- `media.discovered`
- `media.updated`
- `stream.registered`
- `stream.health_changed`
- `programme.updated`
- `tag.associated`
- `broadcaster.updated`
- `recommendation.impression`
- `recommendation.play_started`
- `recommendation.play_progressed`
- `recommendation.play_completed`
- `recommendation.skipped`
- `recommendation.liked`
- `recommendation.disliked`
- `follow.created`
- `follow.removed`
- `availability.evaluated`
- `playback.session_issued`
- `playback.session_denied`
- `entitlement.created`
- `entitlement.changed`
- `receiver.registered`
- `receiver.health_changed`
- `receiver.lease_created`
- `receiver.lease_released`

## Event invariants

- Every event has a unique event ID.
- Every event has an aggregate ID/type.
- Every event has occurred-at and recorded-at timestamps.
- Every event has a correlation/execution ID.
- Sensitive payload values are omitted or tokenized.
- Consumers must tolerate duplicate delivery.
