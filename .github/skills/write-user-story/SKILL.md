---
name: write-user-story
description: Write a structured user story spec using the story template and save it to docs/specs/. Use when turning a business need or Jira ticket into a spec.
---
# Write User Story

1. Gather input: business need, Jira ticket (via Atlassian MCP if given), and related files in `docs/specs/` and `docs/architecture.md`.
2. Copy the structure of [story-template.md](./story-template.md).
3. Fill every section: Goal, Actors, Preconditions, Given/When/Then Acceptance Criteria, Edge Cases, Out of Scope.
4. Apply `.github/instructions/specs.instructions.md`: measurable terms only, no vague words.
5. Record unknowns as `OPEN QUESTION:` and ask the user before finalizing.
6. Save as `docs/specs/<ISSUE-KEY-or-slug>.md` (kebab-case).
7. Do not touch `src/` or `tests/`.
