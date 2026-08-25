# Development Workflow

This process is derived from the WorkflowOS pattern used by the development team.

## Authorities

- Product direction and major business decisions: User.
- Architecture, requirements, decomposition, evidence review, and architecture-change control: Architect/Reviewer (ChatGPT).
- Implementation: assigned coding agent (initially Z.ai).
- Android-specific implementation later: Gemini/Android Studio under frozen contracts.

## Lifecycle

```text
DRAFT
  -> READY
  -> ASSIGNED
  -> IMPLEMENTING
  -> PR_OPEN
  -> VERIFYING
  -> ARCHITECT_REVIEW
        |\
        | -> CHANGES_REQUESTED -> IMPLEMENTING
        | -> ARCHITECTURE_CHANGE_REQUIRED -> ARCHITECTURE_CHANGE_REQUEST
        | -> APPROVED -> MERGED -> VERIFIED
```

Implementation agents do not directly mutate authoritative workflow state or frozen architecture.

## Work item rules

Each work item must identify:

- architecture version
- requirement IDs
- acceptance criteria
- dependencies
- constraints
- verification method
- expected evidence
- scope/out-of-scope

## Evidence rules

An agent's statement that a feature is complete is not evidence. Acceptance criteria are evaluated from objective artifacts such as:

- tests
- static architecture checks
- integration results
- screenshots/video where applicable
- API contract tests
- logs/trace evidence
- seeded data and reproducible fixtures
- rights/entitlement test cases

## Architect review

The architect reviews the implementation independently against the frozen architecture, requirements and verification evidence.

Possible verdicts:

- APPROVED
- CHANGES_REQUESTED
- ARCHITECTURE_CHANGE_REQUIRED

A changes-requested review must identify the failed requirement/criterion, required remediation, and evidence needed to close the finding.

## Merge rule

Only approved work may merge. After merge, verification confirms the merged state and the workflow advances to the next eligible work item.

## Provider neutrality

The implementation may use concrete providers behind adapters, but a provider-specific choice must not leak across the frozen boundary.
