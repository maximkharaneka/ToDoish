# AGENTS.md — Single-File Todo App (Zero-Node Environment)

## 1. Project Overview & Tech Stack
A lightweight, zero-dependency Todo web application built inside a single HTML file.
- **Environment Constraint:** Corporate Windows PC WITHOUT Node.js, npm, or npx.
- **Application:** `src/index.html` (HTML5 + embedded `<style>` CSS + embedded `<script>` Vanilla ES6+ JS).
- **Persistence:** Browser `localStorage` (key: `todo_items_v1`).
- **Automated Testing Harness:** Pure browser E2E test runner in `tests/e2e/runner.html` (loads `src/index.html` inside an `<iframe>` and verifies DOM + `localStorage` assertions).

## 2. Repository Map
Load only the folders relevant to your active role:
- `docs/specs/` — Living product specifications and acceptance criteria (BA / PM zone).
- `src/index.html` — Complete application source code (Developer zone).
- `tests/e2e/runner.html` — In-browser automated E2E test suite (QA zone).
- `.github/agents/` & `.github/skills/` — Role definitions and task workflows.
- `.tmp/` — Git-ignored local sandbox for temporary drafts and attachments.

## 3. Verification Workflow (Zero-CLI Loop)
- **Local Server:** Served via VS Code **Live Preview** extension (`http://127.0.0.1:3000`).
- **App URL:** `http://127.0.0.1:3000/src/index.html`
- **Automated E2E Test Suite URL:** `http://127.0.0.1:3000/tests/e2e/runner.html`
- Static validation: Agents must verify HTML structure, exact `data-testid` attributes against `docs/specs/todo-core.md`, and JavaScript syntax before finishing.

## 4. Workflow & Role Boundaries
1. **Spec First:** Always read `docs/specs/todo-core.md` before modifying `src/index.html` or `tests/e2e/`. If requirements are ambiguous, stop and ask.
2. **Strict Separation of Duties:**
   - **BA / PM** edits ONLY `docs/specs/`.
   - **Developer** edits ONLY `src/index.html`. Never modify `tests/e2e/`.
   - **QA** edits ONLY `tests/e2e/runner.html` and reports bugs. Never modify `src/index.html`.

## 5. Strict Taboos (Do NOT Violate)
- **NO Node / CLI Commands:** NEVER execute `node`, `npm`, `npx`, `playwright`, or package installers in the terminal — they are absent and blocked by corporate Application Protection.
- **Single-File App Constraint:** Do NOT create external `.css` or `.js` files for the app, and do NOT use external CDNs or frameworks.
- **XSS Security:** NEVER render user-typed todo text via `innerHTML`. Always use `textContent` or safe DOM APIs.
- **Testability:** Every interactive element must expose the exact `data-testid` defined in `docs/specs/todo-core.md`.