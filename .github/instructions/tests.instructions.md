---
description: Rules for unit and Playwright E2E tests
applyTo: "tests/**"
---
# Test Rules

- Test against the **spec** in `docs/specs/`, never against implementation quirks. If the app contradicts the spec, report a bug; do not adjust the test to match it.
- Use role-based locators first (`getByRole`, `getByLabel`, `getByText`, `getByTestId` as fallback). No brittle CSS/XPath chains.
- Never use `waitForTimeout` or fixed sleeps; rely on Playwright auto-waiting and web-first assertions (`expect(locator).toBeVisible()`).
- Never use `.skip`, `.fixme`, `.only`, or empty/trivial assertions (`expect(true).toBe(true)`).
- Every test has meaningful assertions, is independent, and sets up its own data.
- Name tests after the acceptance criterion they verify.
