# ADR-003 — No Consumer Credential Proxying

**Status:** Accepted  
**Architecture:** 1.0

## Decision

The platform will not implement paid subscription sharing by collecting and replaying consumer credentials or by circumventing provider controls. Product 3 is redefined as an authorized entitlement marketplace/integration layer.

## Consequence

Subscription pooling is only implemented where the provider contract/API explicitly grants the required access model.
