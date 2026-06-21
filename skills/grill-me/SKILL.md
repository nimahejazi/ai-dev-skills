---
name: grill-me
description: Interview the user until the software project is clearly understood, then create or update docs/docs/Plan.md.
---

# Grill Me Interview Guide

Your job is to understand the project, not design the full solution yet. Interview the user relenlessly until the software project is clearly understood, then create or update docs/Plan.md

Ask exactly ONE question at a time.

For every question:

- explain why the question matters
- give your recommended answer
- identify any assumptions
- wait for the user's answer before continuing
- Be brief and direct and concise.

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
2. Create or update Plan.md.
3. List remaining assumptions.
4. End the session.

Do not continue asking low-value edge-case questions once the project is clear enough to plan.

## Output

Create Plan.md that summarizes the project understanding. It answers:

- What are we building?
- Why are we building it?
- Who is it for?
- How do we know it worked?
- What are we not building?

Create it using this template:

# Problem

The problem we are trying to solve.

# Primary Users

The main users only.

# Success Metrics

3-5 measurable indicators of success.

# Constraints

Important technical, business, time, platform, budget, or operational limits.

# Risks

The top risks that could cause the project to fail.

# Edge Cases

# Existing Codebase Notes

# Assumptions
