---
name: to-issues
description: Break a plan, spec, or PRD into independently-grabbable issues on the project issue tracker using tracer-bullet vertical slices. 
---

# To Issues

Break a plan into independently-grabbable issues using vertical slices (tracer bullets).


## Process

### 1. Gather context

For this purpose, read:
- docs/PRD.md

### 2. Explore the codebase (optional)

If you have not already explored the codebase, do so to understand the current state of the code. 

Look for opportunities to prefactor the code to make the implementation easier. "Make the change easy, then make the easy change."

### 3. Draft vertical slices

Break the plan into **tracer bullet** issues. Each issue is a thin vertical slice that cuts through ALL integration layers end-to-end, NOT a horizontal slice of one layer.

<vertical-slice-rules>

- Each slice delivers a narrow but COMPLETE path through every layer (schema, API, UI, tests)
- A completed slice is demoable or verifiable on its own
- Any prefactoring should be done first

</vertical-slice-rules>

### 4. Slice Breakdown 

Present the proposed breakdown as a numbered list. For each slice, show:

- **Title**: short descriptive name
- **Description**: A concise description of this vertical slice.
- **Blocked by**: which other slices (if any) must complete first
- **User stories covered**: which user stories this addresses (if the source material has them)
- **Acceptance criteria**: What must be true for this slice to be considered complete and ready for review.
  - [ ] Criterion 1
  - [ ] Criterion 2
  - [ ] Criterion 3
