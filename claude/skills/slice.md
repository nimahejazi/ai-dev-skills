---
name: slice
description: Create docs/roadmap/Roadmap.md and small dependency-aware vertical slices from docs/product/PRD.md and docs/product/Architecture.md.
---

# Slice Planning

Read:

- docs/product/PRD.md
- docs/product/Architecture.md

Create:

- docs/roadmap/Roadmap.md
- docs/slices/S01.md
- docs/slices/S02.md
- docs/slices/S03.md
- etc.

The goal is to create small vertical slices that local coding agents can implement one at a time.

## What Is a Slice?

A slice is a small, user-visible, end-to-end unit of work.

A good slice:

- delivers user-visible value
- crosses all necessary layers
- is independently testable
- is demoable
- can be completed in 1-3 days
- has fewer than 5 acceptance criteria when possible

Bad slices:

- "Create database"
- "Build backend"
- "Build frontend"
- "Set up models"
- "Create all auth"

Good slices:

- "User can create an account"
- "User can upload a resume"
- "User can view parsed resume fields"
- "User can see first job match"
- "User can save one job"

## Dependency Analysis

For each slice, determine dependencies by asking:

"Can this slice be completed and verified without another slice already existing?"

If no, list the required earlier slices.

Each slice must include:

- Depends On
- Unlocks

## Roadmap.md

Create Roadmap.md with:

# Roadmap

## Slice List

A table with:

| ID | Title | Depends On | Unlocks | Size | Status |

## Dependency Graph

Use a simple text diagram.

Example:

S01 Upload Resume
  ↓
S02 Parse Resume
  ↓
S03 Match Jobs

If branches exist:

S01 Authentication
  ├─ S02 User Profile
  └─ S03 User Settings

## Critical Path

List the sequence of slices that must happen in order.

## Parallel Work

List slices that can be built independently after their dependencies are satisfied.

## Build Order

Recommended order of implementation.

## Slice File Template

Create each slice file using this template:

# [Slice ID]: [Title]

## Goal

One sentence describing the user-visible outcome.

## User Value

Why this matters to the user.

## Acceptance Criteria

- [ ] Criterion 1
- [ ] Criterion 2
- [ ] Criterion 3

Keep this list small.

## Depends On

- Slice ID and title

Or:

None

## Unlocks

- Slice ID and title

Or:

None

## Relevant Components

Reference component names from Architecture.md.

## Risks

Specific risks for this slice.

## Definition of Done

- [ ] Acceptance criteria are met
- [ ] Tests cover the core behavior
- [ ] No obvious regressions
- [ ] User-visible behavior can be demonstrated

## Size

Small / Medium / Large

If Large, split the slice before finalizing.

## Rules

- Prefer many small slices over few large slices.
- Avoid dependency chains that are longer than necessary.
- Avoid slices that require the local model to understand the entire PRD.
- Do not create implementation plans yet.
- Do not write code.