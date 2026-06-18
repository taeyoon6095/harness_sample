# TodoList Test Strategy

## Required Scenarios

### Core Flow

- App opens.
- Empty state appears when there are no todos.
- User can create a Todo with a valid title.
- Blank title shows validation error.
- User can mark Todo completed.
- User can edit Todo title.
- Empty edited title shows validation error.
- User can delete Todo.
- Data persists or resets according to the selected storage policy.

### Optional Flow

- Filters show all, active, and completed items correctly.

### Accessibility

- Todo input has a label.
- Buttons have clear names.
- Keyboard can complete create, edit, toggle, and delete.
- Completed state is not color-only.

## Status Values

- `PASS`: executed and matched expected result
- `FAIL`: executed and did not match expected result
- `BLOCKED`: cannot execute due to missing implementation or environment
- `NOT RUN`: not executed yet
