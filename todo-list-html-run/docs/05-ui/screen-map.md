# TodoList Screen Map

## Main Screen

Primary user actions:
- Create Todo
- View Todo list
- Toggle completed
- Edit Todo title
- Delete Todo

Optional actions:
- Filter by all, active, completed
- Search

## States

### Empty

Show a concise empty state when there are no todos.

### Error

Show a visible error message when validation or persistence fails.

### Creating

Disable duplicate submit while create action is pending if async storage/API is used.

### Editing

Allow save and cancel. If save fails, preserve the previous title.

### Completed

Completed Todo items should be visually distinct without relying on color alone.

## Components

- `TodoApp`
- `TodoInput`
- `TodoList`
- `TodoItem`
- `TodoEditor`
- `ErrorBanner`
- `TodoFilters`
