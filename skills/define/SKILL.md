---
name: define
description: 'Use when the user runs /define or wants to capture requirements: records them in Plan.md, works out implementation details, asks about unclear points, and queues them in Tasks.md.'
---
# /define: Define requirements
Working folder: the local project directory. Files: Plan.md, Tasks.md, Review.md (create them if missing). On case-insensitive file systems (macOS) Plan.md and PLAN.md are the same file: if a project plan PLAN.md already exists, append the requirements as a section "Requirements" at its end, never overwrite it, and say so in the overview.
## Steps
1. Take in the requirements given (one or more).
2. Record each one as raw text in Plan.md: ID (R-001, R-002 ...), title, goal, original request, date.
3. For each requirement, work out how it can be implemented in detail: affected files/places in the code, steps, risks, acceptance criteria (testable).
4. If anything is unclear, ask before moving the requirement to Tasks.md. Bundle a few targeted questions. Unclear requirements stay in Plan.md with status "question pending".
5. Move clarified requirements to Tasks.md in this format:
## R-001 Title
Status: open | in progress | waiting for Andreas | done
Goal: ...
Implementation:
- Step 1
- Step 2
Acceptance criteria:
- [ ] ...
Risks/notes: ...
6. Multiple requirements accumulate in Tasks.md as a queue; never overwrite existing entries, only append.
7. Finish with a short overview: what is new in the queue, what needs answers. Point to /develop.
