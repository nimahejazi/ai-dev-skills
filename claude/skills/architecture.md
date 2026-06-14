---
name: architecture
description: Create docs/product/Architecture.md that defines system boundaries and major components.
---

# Architecture

Read:

- docs/product/Plan.md
- docs/product/PRD.md

Create docs/product/Architecture.md.

The architecture defines HOW the system is organized at a high level.

It should help future agents know where responsibilities belong.

## Rules

- Maximum 2 pages.
- Focus on boundaries and responsibilities.
- Avoid implementation tasks.
- Avoid detailed code.
- Avoid specific file paths unless the project already exists and the paths are stable.
- Prefer simple architecture.
- Prefer boring technology.
- Do not over-engineer.

## Output

Create Architecture.md using this template:

# System Overview

High-level explanation of the system.

# Major Components

For each component:

## [Component Name]

Responsibility:

Inputs:

Outputs:

Notes:

# Data Flow

Describe the major flow of data through the system.

# External Dependencies

List important services, APIs, databases, auth providers, storage providers, AI APIs, etc.

# Cross-Cutting Concerns

Include relevant concerns such as:

- authentication
- authorization
- validation
- logging
- error handling
- testing
- observability
- security
- privacy
- performance

# Architectural Decisions

Important decisions and why they were made.

# Risks

Architecture-level risks.