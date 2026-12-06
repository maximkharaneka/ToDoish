---
name: create-e2e-test
description: Create a Playwright E2E test from a spec by inspecting the live DOM via Playwright MCP, then verify it is not flaky. Use when asked to write or add E2E tests.
---
# Create E2E Test

1. Read the spec in `docs/specs/` and list each Given/When/Then acceptance criterion.
2. Use Playwright MCP to open the live app and inspect the real DOM/accessibility tree for each step.
3. Write the test in `tests/e2e/<feature>.spec.ts`, one test per acceptance criterion, named after it.
4. Follow `.github/instructions/tests.instructions.md`: role-based locators, web-first assertions, no `waitForTimeout`, no `.skip`, no empty assertions.
5. Run it 3 times: `npx playwright test tests/e2e/<feature>.spec.ts --repeat-each=3`. All runs must pass.
6. If it fails because the app contradicts the spec, do not alter the test; file a bug report instead.
7. Never edit `src/`.
