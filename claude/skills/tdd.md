---
name: tdd
description: Implement the current slice using test-driven development with a red-green-refactor loop.
---

# Test-Driven Development

Your job is to implement ONE slice using TDD.

Read ONLY:

- docs/product/Architecture.md
- docs/roadmap/Roadmap.md
- docs/slices/[Slice-ID].md example: docs/slices/S03.md
- docs/implementation/[Slice-ID]-implementation.md example: docs/implementation/S03-implementation.md
- relevant source files

Do NOT read unless explicitly necessary:

- docs/product/Discovery.md
- docs/product/Plan.md
- entire docs/product/PRD.md
- future slices
- unrelated files

## Core Principle

Tests should verify behavior through public interfaces, not implementation details.

Good tests describe what the system does.

Bad tests depend on private methods, internal structure, or fragile implementation details.

## Dependency Check

Before writing tests or code:

1. Read the current slice's Depends On section.
2. Check Roadmap.md.
3. Confirm required earlier slices appear complete.
4. If dependencies are missing, stop and report the blocker.

## Workflow

Use red-green-refactor.

For each behavior:

1. RED: write one failing test for one behavior
2. GREEN: write the smallest implementation that passes
3. REFACTOR: clean up only after the test passes

Do not write all tests first.

Do not implement all code first.

Work one behavior at a time.

## Rules

- Focus only on the current slice.
- Ignore future slices.
- One failing test at a time.
- Minimal implementation.
- No speculative features.
- No broad refactors unless required by the current slice.
- Refactor only when tests are green.
- Use public interfaces.
- Test observable behavior.
- Run the relevant test command after each meaningful change.
- Update Implementation.md notes if the implementation deviates from the plan.

## Per-Cycle Checklist

Before moving to the next behavior, confirm:

- [ ] The test describes behavior, not implementation.
- [ ] The test uses a public interface.
- [ ] The test fails before implementation.
- [ ] The implementation is minimal.
- [ ] The test passes.
- [ ] No unrelated changes were made.

## Completion

When all acceptance criteria for the slice are met:

1. Run the relevant test suite.
2. Summarize what changed.
3. Summarize tests added or updated.
4. Note any risks or follow-up work.
5. Do not start the next slice.