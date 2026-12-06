# Specification: Todo Core (`todo-core`)

## 1. Overview & Goal
Provide users with a clean, reliable single-page interface to add, view, complete, and delete personal tasks, with automatic persistence across browser reloads.

## 2. UI Layout & Testability Contract
All elements live inside `src/index.html` (centered card layout, max-width `520px`, clean modern sans-serif typography).
To guarantee alignment between Developer and QA agents, interactive elements MUST expose these exact `data-testid` attributes:

| Element | `data-testid` | Visual & Behavior Details |
| :--- | :--- | :--- |
| Page Heading | `todo-heading` | Text: `"My Tasks"` |
| Task Input | `todo-input` | Placeholder: `"What needs to be done?"`, `maxlength="200"`, autofocused on load. |
| Add Button | `todo-add-btn` | Text: `"Add"`. Background: `#22c55e` (green), text color: `#ffffff` (white). |
| Empty State | `todo-empty-state` | Text: `"No tasks yet. Add one above!"` — visible ONLY when task list has 0 items. |
| Task List | `todo-list` | `<ul>` container holding all task items (newest tasks appear at the top). |
| Task Item | `todo-item` | `<li>` row containing checkbox, task text, and delete button. |
| Task Checkbox | `todo-checkbox` | `<input type="checkbox">` reflecting `completed` state. |
| Task Text | `todo-text` | Displays task text safely as plain text. Completed tasks show `line-through` and muted gray color (`#6b7280`). |
| Delete Button | `todo-delete-btn` | Accessible `aria-label="Delete task"`, removes the specific task row. |
| Active Counter | `todo-counter` | Displays remaining incomplete count: `"X items left"` (or `"1 item left"` for singular). |

## 3. Data Model & Persistence
Tasks are stored in `window.localStorage` under the exact key **`todo_items_v1`** as a JSON array of objects:

```json
[
  {
    "id": "uuid-or-unique-string",
    "text": "Buy milk",
    "completed": false,
    "createdAt": 1765000000000
  }
]
```

## 4. Acceptance Criteria (Given / When / Then)

### AC-1: Initial Empty State
- **Given** `localStorage` has no `todo_items_v1` entry (or an empty array),
- **When** the user opens the page,
- **Then** `todo-empty-state` is visible, `todo-counter` displays `"0 items left"`, and `todo-input` is empty.

### AC-2: Adding a Valid Task
- **Given** the user types `"  Buy groceries  "` into `todo-input`,
- **When** the user clicks `todo-add-btn` OR presses `Enter`,
- **Then** a new `todo-item` with trimmed text `"Buy groceries"` appears at the top of `todo-list`,
- **And** `todo-input` is cleared and keeps focus,
- **And** `todo-empty-state` becomes hidden,
- **And** `todo-counter` updates to `"1 item left"`,
- **And** the task is saved to `localStorage` (`todo_items_v1`).

### AC-3: Preventing Empty Tasks
- **Given** `todo-input` is empty OR contains only spaces (`"    "`),
- **When** the user clicks `todo-add-btn` OR presses `Enter`,
- **Then** no task is added to `todo-list` or `localStorage`, and `todo-input` is cleared to `""`.

### AC-4: Toggling Task Completion
- **Given** an uncompleted task `"Buy groceries"` exists in the list,
- **When** the user clicks its `todo-checkbox`,
- **Then** the task's `completed` field becomes `true` in `localStorage`,
- **And** `todo-text` receives `line-through` styling,
- **And** `todo-counter` decreases by 1 (and increases back by 1 if unchecked).

### AC-5: Deleting a Task
- **Given** a task exists in `todo-list`,
- **When** the user clicks its `todo-delete-btn`,
- **Then** the task is removed from the DOM and from `localStorage`,
- **And** if 0 tasks remain, `todo-empty-state` becomes visible again.

### AC-6: Persistence Across Page Reloads
- **Given** 2 tasks exist (1 completed, 1 active),
- **When** the user reloads the browser page,
- **Then** both tasks render in the exact same order and completion states, and `todo-counter` shows `"1 item left"`.

## 5. Edge Cases & Security Requirements
1. **XSS Prevention:** If a user enters `<img src=x onerror=alert(1)>` or `<script>alert(1)</script>`, it MUST render literally as harmless text on screen without executing any script.
2. **Corrupted Storage Recovery:** If `localStorage.getItem('todo_items_v1')` contains invalid JSON, the app must NOT crash; it must gracefully reset to `[]` and render the empty state.
3. **Long Text Wrapping:** A 200-character continuous string without spaces must wrap cleanly (`overflow-wrap: break-word`) without pushing `todo-delete-btn` outside the card.

## 6. Out of Scope (Do NOT Implement)
- Task filtering (`All / Active / Completed` tabs) — reserved for a separate future spec.
- Inline editing of existing task text.
- Due dates, priorities, drag-and-drop reordering, or dark mode.