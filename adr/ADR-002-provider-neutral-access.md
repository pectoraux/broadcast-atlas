# ADR-002 — Provider-Neutral Media and AI Access

**Status:** Accepted  
**Architecture:** 1.0

## Decision

AI, streams, rights sources, EPG, billing, entitlement providers and receivers are integrated through adapters. Core domain objects and workflows use normalized internal contracts.

## Consequence

The platform can change providers without rewriting the product domain, and multiple providers can compete inside the same category.
