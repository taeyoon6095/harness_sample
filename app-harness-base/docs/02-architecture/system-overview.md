# System Overview

## Default Stack

앱 성격에 따라 선택합니다.

- Static app: HTML, CSS, JavaScript
- Frontend app: React/Vite or another selected framework
- Backend app: API server when persistence, auth, or external integration is needed
- Storage: localStorage, file, database, or API

## App Flow

```mermaid
flowchart LR
  User["User"] --> UI["App UI"]
  UI --> State["Client State"]
  State --> Storage["Storage"]
```

## Boundaries

- UI owns interaction, presentation, loading, empty, and error states.
- Domain logic owns app rules and validation.
- Storage owns persistence.
- QA owns verification evidence and release recommendation.

## Key Decisions To Make

- Is this a static app or a server-backed app?
- Where is data stored?
- Does the app need authentication?
- What is the first usable screen?
