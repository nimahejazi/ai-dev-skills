---
name: implement
description: Implement one slice of docs/Issues.md.
---

# Implementation Plan for Slices of docs/Issues.md

Your job is to implement one slice from docs/Issues.md -- that is not blocked by another slice -- with /tdd.

After implementing, mark the slice as checked in docs/Issues.md and give a summary of your work.

## Test-Driven Development

All development should be satisfy /tdd.

## Dependency Check

Before planning implementation:

1. Read the current slice's Depends On section.
2. Check docs/PRD.md.
3. Determine whether dependencies appear completed.
4. If a required dependency is not complete, stop and report the blocker.

## Stop Conditions

Stop if:

- dependencies are missing
- acceptance criteria are unclear
- the slice is too large
