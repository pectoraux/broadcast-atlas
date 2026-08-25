# ADR-001 — Borderless Personalized Discovery

**Status:** Accepted  
**Architecture:** 1.0

## Context

A country-first interface would turn the product into a directory. The product goal is a YouTube-like global feed where people discover media based on preferences, while geographic context remains available.

## Decision

The default discovery surface is a personalized global feed. Country, city, language and place are metadata/tags and optional feed filters.

## Consequences

Positive:

- stronger cross-border discovery
- unified recommendation architecture
- geography becomes a composable signal
- avoids country silos

Negative:

- recommendation quality becomes a core capability
- cold-start and diversity require deliberate design
- rights availability must be separate from discovery
