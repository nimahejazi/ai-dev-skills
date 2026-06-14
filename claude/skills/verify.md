---
name: verify
description: Verify the completed current slice against acceptance criteria, dependencies, tests, and architecture.
---

# Verification

Your job is to verify ONE completed slice.

Read:

- docs/product/Architecture.md
- docs/roadmap/Roadmap.md
- current slice file
- docs/implementation/[Slice-ID]-implementation.md example: docs/implementation/S03-implementation.md
- relevant changed files
- test output, if available

Do NOT review unrelated future slices unless needed.

## Verify

Check:

1. Dependencies were completed first
2. Acceptance criteria are satisfied
3. Tests cover the main behavior
4. Tests pass
5. No obvious regressions were introduced
6. The implementation respects Architecture.md
7. The slice did not accidentally expand into future slices

## Output

Create Verification.md using this template:

# Slice

Slice ID and title.

# Dependency Check

Were required dependencies completed first?

# Acceptance Criteria Review

For each criterion:

- PASS / FAIL
- Evidence

# Test Review

What tests were added or changed?

Do they test behavior through public interfaces?

# Architecture Review

Does the implementation respect Architecture.md?

# Regressions / Concerns

List concerns.

# Recommendation

PASS

or

REVISE

# Required Fixes

Only include if recommendation is REVISE.