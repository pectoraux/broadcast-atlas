# Rights and Entitlement Architecture

## Principle

Broadcast Atlas is not an unlicensed stream proxy. A discovered URL is data, not proof of redistribution authority.

## RightGrant

A RightGrant records the legal/contractual basis for a permitted use. It should identify:

- rights holder/provider
- source/provenance
- media scope
- usage type
- territory
- platform/device scope
- temporal validity
- evidence document/reference
- review status

## Availability evaluation

At playback request time evaluate:

```text
media
+ source
+ user territory/context
+ device/platform
+ current time
+ right grants
+ entitlement if required
+ provider constraints
= allow / deny / redirect / request entitlement
```

## Discovery vs playback

A record can be globally discoverable while playback is limited. The UI should communicate availability explicitly instead of deleting the content from the graph.

## Entitlement model

An entitlement is an authorization grant from an official provider, broadcaster, distributor, or Atlas-controlled product.

Supported future mechanisms may include:

- official provider OAuth/account linking
- provider API authorization
- partner entitlements
- seats/family memberships explicitly sold for third-party use
- Atlas-issued packages under a provider contract

Unsupported mechanisms:

- consumer password pooling
- credential resale without provider authorization
- DRM circumvention
- unauthorized restreaming of premium feeds
- concurrency/territory bypass

## Provider-neutral contract

Provider adapter must expose concepts such as:

- catalog/product lookup
- entitlement check
- entitlement create/activate where authorized
- entitlement revoke
- playback authorization
- concurrency/device constraints
- webhook/event synchronization

Provider-specific credentials remain behind the secret boundary.
