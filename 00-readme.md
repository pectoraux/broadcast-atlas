# Broadcast Atlas — Specification Package

**Architecture Version:** 1.0
**Status:** FROZEN
**Product codename:** Broadcast Atlas
**Purpose:** Authoritative architecture, requirements, implementation work plan, dependency graph, research gates, and development workflow for a borderless personalized live-media platform spanning radio, television, remote reception, and authorized media entitlements.

## Product mission

Build a global live-media network that lets people discover and experience radio and television from anywhere in the world through a personalized, YouTube-like feed. Geography is metadata and discovery—not a silo. Rights and entitlement determine playback availability, not whether content can be discovered.

## Architectural thesis

> A global media graph with personalized discovery, live playback, rights-aware availability, and provider-neutral entitlement access.

## Core principles

1. **Borderless discovery:** the default home experience is global and personalized.
2. **Geography as metadata:** country/city/place are tags, filters, and discovery surfaces.
3. **Live-first:** current broadcasts are first-class content.
4. **Radio and TV are one media graph:** modality differs; domain identity does not.
5. **Rights-aware, not rights-blind:** discovery can be global while playback obeys territorial/provider rights.
6. **Provider independence:** stream, AI, identity, billing, entitlement, and receiver providers sit behind adapters.
7. **Evidence over claims:** implementation is complete only when acceptance criteria have objective evidence.
8. **Architecture immutability:** frozen architecture changes require an Architecture Change Request and a new version.
9. **AI is an infrastructure capability:** recommendation, metadata extraction, classification, moderation, and routing use provider-neutral interfaces.
10. **No credential proxying:** the platform must not depend on collecting or replaying consumer passwords for third-party paid services.

## Development roles

**Project Architect / Reviewer:** ChatGPT. Owns architecture, requirements, work-item decomposition, architecture review, acceptance evidence review, and architecture-change control.

**Implementer:** Z.ai for web/backend work; later Gemini/Android Studio for Android-specific implementation under the same frozen contracts.

**Product Authority:** User. Owns product direction, priorities, business decisions, and approval of architecture changes.

## Ready-to-implement rule

A work item is ready only when dependencies are satisfied, the architecture version is identified, acceptance criteria and verification are explicit, evidence requirements are explicit, scope/out-of-scope are explicit, and no unresolved architecture ambiguity blocks implementation.

## Package

- `architecture.md` — frozen architecture.
- `architecture-lock.md` — immutable invariants.
- `requirements.md` — product/technical requirements and acceptance criteria.
- `work-items.md` — bounded implementation/research backlog.
- `dependency-graph.md` — sequencing/eligibility.
- `domain-model.md` — canonical domain entities.
- `data-model.md` — persistence and versioning.
- `event-model.md` — event contracts.
- `recommendation-architecture.md` — personalized discovery.
- `rights-entitlement.md` — rights and authorized access model.
- `ai-architecture.md` — provider-neutral AI gateway and agent roles.
- `api-contract.md` — service/API boundaries.
- `security-privacy.md` — security, privacy, tenancy.
- `research-plan.md` — feasibility gates and evidence plan.
- `development-workflow.md` — WorkflowOS-derived workflow.
- `adr/` — architecture decision records.
