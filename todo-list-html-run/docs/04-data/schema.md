# TodoList Data Schema

## Storage Type

localStorage

Storage key:

```text
todo-list-html-run-v1
```

## Entity: Todo

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| id | string | yes | unique identifier |
| title | string | yes | trimmed, max length 200 |
| completed | boolean | yes | default false |
| createdAt | string | yes | ISO datetime |
| updatedAt | string | yes | ISO datetime |

## Optional Fields

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| priority | LOW \| MEDIUM \| HIGH | no | optional feature |
| dueDate | string | no | optional feature |

## Constraints

- `title` must not be empty after trimming.
- `completed` defaults to false.
- deleted items are removed unless soft delete is explicitly added.

## Persistence Notes

- localStorage stores data only for the current browser.
- Clearing browser storage removes all Todo data.
