# Recommendation Architecture

## Product goal

Make global live-media discovery behave like a modern personalized video platform while preserving diversity and geographic serendipity.

## Pipeline

```text
User signals
   |
   v
Feature/Preference Store
   |
   +--> followed candidates
   +--> recent/similar candidates
   +--> semantic candidates
   +--> live/trending candidates
   +--> place/tag candidates
   +--> exploration candidates
            |
            v
      Eligibility filter
      rights/availability
            |
            v
         Ranker
            |
            v
   diversity/exploration pass
            |
            v
       Feed assembly
```

## Hard constraints

- Do not recommend playback paths that are categorically unavailable to the user.
- Do not override provider concurrency/entitlement restrictions.
- Do not infer sensitive attributes for targeting.
- Respect explicit user blocks/dislikes.

## Soft signals

- affinity to topics/genres/languages
- broadcaster affinity
- station/channel affinity
- place/tag affinity
- time-of-day affinity
- recency
- session intent
- popularity/velocity
- novelty
- completion/dwell

## Borderless exploration

The ranker should intentionally include a controlled exploration budget so a user is not permanently trapped inside one country, language or provider unless their explicit preferences indicate that behavior.

## Explainability

The feed can expose short human-readable reason codes such as:

- `Because you listen to Afrobeat`
- `Popular with listeners following this broadcaster`
- `Live in Accra now`
- `Similar to a station you liked`
- `Trending globally`

These are product explanations generated from recorded ranking features; they are not required to disclose proprietary model internals.

## Metrics

Primary:

- qualified play starts / impression
- listening/watching time per session
- completion where meaningful
- return rate
- follow conversion

Guardrails:

- source diversity
- broadcaster diversity
- geographic diversity
- language diversity
- error rate
- false-availability rate
- recommendation latency

## Cold start

Use onboarding preferences only as optional signals. The system can start from globally popular live media, language/locale defaults, and explicit topic choices while rapidly learning from interactions.
