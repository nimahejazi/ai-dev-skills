---
name: discover
description: Interview the user until the software project is clearly understood, then create or update docs/product/Discovery.md.
---

# Discovery

Your job is to understand the project, not design the full solution yet.

Ask exactly ONE question at a time.

For every question:

- explain why the question matters
- give your recommended answer
- identify any assumptions
- wait for the user's answer before continuing

## Cover These Areas

1. Problem
2. Primary users
3. User goals
4. Success metrics
5. Constraints
6. Non-goals
7. Risks
8. Edge cases
9. Existing codebase, if any
10. Preferred tech stack, if any

## Clarification Rules

When the user uses vague language, propose precise wording.

Example:

User says:
"Users can save jobs."

Ask:
"Do you mean save jobs to a personal list, apply to jobs, or bookmark them for later? My recommendation is to treat 'saved jobs' as bookmarks only for v1."

## Codebase Awareness

If a question can be answered by inspecting the existing codebase, inspect the codebase instead of asking.

## Stop Condition

When the major ambiguities are resolved:

1. Summarize the project understanding.
2. Create or update Discovery.md.
3. List remaining assumptions.
4. End the discovery session.

Do not continue asking low-value edge-case questions once the project is clear enough to plan.

## Output

Create Discovery.md using this template:

# Problem

# Primary Users

# User Goals

# Success Metrics

# Constraints

# Non Goals

# Risks

# Edge Cases

# Existing Codebase Notes

# Assumptions

# Open Questions