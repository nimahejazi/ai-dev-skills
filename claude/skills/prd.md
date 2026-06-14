---
name: prd
description: Create a lean product requirements document from docs/product/Plan.md.
---

# Lean PRD

Read docs/product/Plan.md.

Create docs/product/PRD.md.

The PRD defines WHAT the product must do.

It should not define HOW the code should be implemented.

## Rules

- Maximum 3 pages.
- No code.
- No file paths.
- No database schema.
- No API contracts unless absolutely necessary.
- No implementation tasks.
- Requirements must describe observable behavior.
- Keep it lean enough that it can later be converted into small vertical slices.

## Output

Create PRD.md using this template:

# Overview

Brief summary of the product or feature.

# User Stories

Use this format:

As a [user],
I want [capability],
so that [benefit].

# Functional Requirements

Numbered list of product requirements.

# Acceptance Criteria

Observable behaviors that prove the product works.

# Out of Scope

Things this PRD does not cover.

# Assumptions

Assumptions that affect requirements.

# Open Questions

Only include questions that block slicing or architecture.