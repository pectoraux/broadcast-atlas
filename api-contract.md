# API Contract Overview

This document freezes domain-level API responsibilities, not a particular HTTP/GraphQL transport.

## Discovery

- `GET /feed`
- `GET /live-now`
- `GET /search`
- `GET /tags/{tagId}/feed`
- `GET /places/{placeId}/feed`

## Media

- `GET /media/{mediaId}`
- `GET /media/{mediaId}/programmes`
- `GET /broadcasters/{broadcasterId}`

## Playback

- `POST /playback/sessions`
- `GET /playback/sessions/{sessionId}`

Playback session creation must invoke availability/entitlement evaluation.

## Social/preference

- `POST /follows`
- `DELETE /follows/{id}`
- `POST /feedback`
- `GET /profile/preferences`

## Entitlements

- `GET /providers`
- `GET /providers/{providerId}/products`
- `POST /entitlements/authorize`
- `GET /entitlements`

Provider-specific endpoints are adapter implementations, not public domain contracts.

## Receivers

- `GET /receivers/search`
- `POST /receivers/{receiverId}/leases`
- `POST /receivers/{receiverId}/tune`
- `DELETE /receivers/{receiverId}/leases/{leaseId}`

Receiver control requires an active valid lease.

## Error model

Errors expose stable domain error codes; provider-native error formats are normalized.
