# AI Development Skills

A set of skills for AI agents to practice good software engineering techniques for a successful software development using AI.

## Workflow
`/discover -> /plan -> /prd -> /architecture -> /slice -> /implement -> /tdd -> /verify`

### /discover
An idea → fully understanding the problem  
Creates `docs/product/Discover.md` file.

**Example prompt to run**
```
/discover

I want to build [describe your idea].

Interview me one question at a time until we have a clear shared understanding.
Then create docs/product/Discovery.md.
```


### /plan
Convert discovery into a concise plan.  
Creates `docs/product/Plan.md`

**Example prompt to run**
```
/plan

Read docs/product/Discovery.md and create a concise one-page docs/product/Plan.md.
```

### /prd
Defines product requirement  
Creates `docs/product/PRD.md`

**Example prompt to run**
```
/prd

Read docs/product/Plan.md and create a lean docs/product/PRD.md.

Keep it under 3 pages.
Focus on what the product must do, not how to build it.
```

### /architecture
Defines boundries.  
Creates `docs/product/Architecture.md`.

**Example prompt to run**
```
/architecture

Read docs/product/Plan.md and docs/product/PRD.md.

Create docs/product/Architecture.md.

Focus on system boundaries, major components, data flow, and dependencies.
Do not create implementation tasks yet.
```

### /slice
Create work items that local models can finish.  
Creates `/docs/roadmap/Roadmap.md` and `docs/slices/slices/SXX.md` where XX is 01, 02, ...  

**Example prompt to run**
```
/slice

Read docs/product/PRD.md and docs/product/Architecture.md.

Create docs/roadmap/Roadmap.md and docs/slices/S01.md, docs/slices/S02.md, etc.

Each slice must be small, vertical, dependency-aware, and suitable for a local coding model.
Make dependencies explicit with Depends On and Unlocks.
```


### /implement
Create an action plan of how to run a slice.  
Creates `docs/implementations/[Slice-ID]-implementation.md` where `[Slice-ID]` is `S01`, `S02`, ...

**Example prompt to run**
```
/implement

Read only:

- docs/product/Architecture.md
- docs/roadmap/Roadmap.md
- docs/slices/S03.md
- relevant source files

Create implementation markdown file for S03 only.

Do not read docs/product/Discovery.md, docs/product/Plan.md, the full docs/product/PRD, or future slices unless absolutely necessary.
First check whether S03's dependencies are complete.
```


### /tdd
Implement a slice with tdd design in mind.

**Example prompt to run**
```
/tdd

Implement docs/slices/S03.md using TDD.

Read only:

- docs/product/Architecture.md
- docs/roadmap/Roadmap.md
- docs/slices/S03.md
- docs/implementation/S03-implementation.md
- relevant source files

Use red-green-refactor.
One failing behavior test at a time.
Do not start future slices.
```

### /verify
Verify if the implementation is done right.

**Example prompt to run**
```
/verify

Verify docs/slices/S03.md.

Read:

- docs/product/Architecture.md
- docs/roadmap/Roadmap.md
- docs/slices/S03.md
- docs/implementation/S03-implementation.md
- changed files
- test output

Create docs/verification/Verification.md.

Return PASS or REVISE.
```



