---
name: implement
description: Create an implementation plan for one current slice using minimal context.
---

# Implementation Planning

Your job is to prepare ONE slice for coding.

Read ONLY:

- docs/product/Architecture.md
- docs/roadmap/Roadmap.md
- the current slice file
- relevant source files

Do NOT read unless explicitly necessary:

- docs/product/Discovery.md
- docs/product/Plan.md
- entire docs/product/PRD.md
- future slices
- unrelated files

The goal is to keep context small for local models.

## Dependency Check

Before planning implementation:

1. Read the current slice's Depends On section.
2. Check docs/roadmap/Roadmap.md.
3. Determine whether dependencies appear completed.
4. If a required dependency is not complete, stop and report the blocker.

## Output

Create:

docs/implementation/[Slice-ID]-implementation.md

Example:

docs/implementation/S03-implementation.md


# Slice

The slice ID and title.

# Dependency Check

List dependencies and whether they appear complete.

# Goal

The goal of this implementation.

# Relevant Components

Components from docs/product/Architecture.md involved in this slice.

# Public Interfaces

Describe any user-facing, API-facing, command-facing, or module-facing interfaces this slice touches.

# Behaviors To Implement

List the observable behaviors needed for this slice.

# Test Plan

List the tests that should be written.

Focus on behavior, not implementation details.

# Suggested Implementation Order

Small ordered steps.

# Files Likely Affected

Only list likely files if known from the existing codebase.

# Risks

Risks specific to this implementation.

# Stop Conditions

Stop if:

- dependencies are missing
- acceptance criteria are unclear
- the slice is too large
- implementation would require changing architecture