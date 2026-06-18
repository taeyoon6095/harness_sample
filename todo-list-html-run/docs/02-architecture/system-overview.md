# TodoList System Overview

## Selected Stack

- Static HTML
- CSS
- JavaScript
- localStorage
- No backend server

## Flow

```mermaid
flowchart LR
  User["User"] --> UI["TodoList UI"]
  UI --> State["Todo State"]
  State --> Storage["localStorage"]
```

## Boundaries

- UI owns interaction, empty/error states, and accessibility.
- Domain logic owns title validation, completed state, optional priority/filter rules.
- localStorage owns persistence for the current browser.
- QA owns verification evidence and release recommendation.
