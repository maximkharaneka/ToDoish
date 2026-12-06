---
description: Rules for writing specs and user stories
applyTo: "docs/specs/**"
---
# Spec Writing Rules

- Every spec must include acceptance criteria in **Given / When / Then** form; each criterion must be independently testable.
- List edge cases and negative scenarios (invalid input, permissions, empty/max values, failures, concurrency).
- Banned without measurable metrics: "fast", "quick", "user-friendly", "intuitive", "robust", "scalable", "simple". Write e.g. "responds in under 300 ms at p95".
- State scope explicitly, including an "Out of Scope" section.
- Do not describe implementation details; describe observable behavior.
- Mark unknowns as `OPEN QUESTION:` rather than guessing.
