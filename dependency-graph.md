# Dependency Graph

```text
BA-001
 ├── BA-002
 ├── BA-005
 ├── BA-006
 └── BA-008

BA-002 -> BA-003
BA-001 + BA-005 + BA-003 -> BA-004
BA-001 + BA-005 -> BA-009
BA-004 + BA-009 -> BA-010
BA-001 -> BA-011 -> BA-012
BA-003 -> BA-013
BA-002 + BA-006 + BA-008 -> BA-014

BA-014 -> BA-007 validation at scale
BA-003 + BA-007 + BA-014 -> TV product hardening

BA-001 -> BA-015 -> BA-016 -> BA-017

BA-001 -> BA-018 -> BA-019 -> BA-020

BA-004 + BA-006 + BA-023 -> BA-021
BA-002 + BA-006 + BA-023 -> BA-022
BA-002 + BA-007 + BA-018 -> BA-023
BA-009 + frozen API contracts -> BA-024
BA-007 + frozen API contracts -> BA-025
```

## First eligible implementation sequence

1. BA-001
2. BA-002 (in parallel only if it does not modify frozen architecture)
3. BA-003
4. BA-005
5. BA-004
6. BA-006
7. BA-008

BA-007 is the principal TV gate and should not be treated as a hidden dependency of the radio MVP.
