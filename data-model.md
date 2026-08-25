# Data Model Rules

## Authority

PostgreSQL is authoritative. Redis, search indexes, vector indexes and recommendation caches are derived/transient.

## Identity rules

- Canonical entities use stable internal IDs.
- External identifiers are stored as source-scoped identifiers.
- Same-name stations/channels must never be merged solely on name similarity.
- Source provenance is mandatory for imported records.

## Stream source fields

At minimum:

- `id`
- `media_object_id`
- `source_type`
- `protocol`
- `locator_ref`
- `source_provider`
- `provenance_id`
- `health_status`
- `last_health_check_at`
- `rights_scope_id`
- `platform_scope`
- `is_active`

The locator may be secret or tokenized; it must not be assumed to be public redistribution authority.

## Rights data

At minimum:

- territory scope
- platform/device scope
- usage type
- start/end validity
- provider/broadcaster
- evidence/provenance reference
- review status

## Recommendation data

Events are append-oriented and timestamped. Derived preference features are versioned. Ranking model/configuration is versioned so a past recommendation can be explained and audited.

## Entitlement data

Never store third-party consumer passwords in entitlement records.

Represent:

- provider
- provider entitlement ID
- product/package
- user/customer reference
- status
- seats/concurrency if provided
- territory/device constraints
- validity
- provider authorization metadata

## Audit

Rights, entitlement, playback issuance, receiver control, moderation actions, account-security events and admin mutations are audit-worthy.
