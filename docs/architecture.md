# System Architecture

> High-level architectural overview of **while ai thinks** for portfolio showcase purposes. Replace any generic service names below with the exact stack used in the original team repository if different.

```mermaid
flowchart LR
    Client["Web Client (Frontend)"] -->|REST JSON| API["Backend API Server"]
    API --> Auth["Auth / Registration Module"]
    API --> Posts["Posts & Interactions (Like / Report)"]
    Auth --> DB[("Relational Database")]
    Posts --> DB
```

## Key Flows I Worked On

1. **Like Toggle API:** Idempotent toggle between liked / unliked state with server-side count consistency and unique `(user_id, post_id)` constraint.
2. **Report Submission API:** Authenticated content reporting with reason validation, duplicate-report guard, and status tracking (`pending`, `reviewed`, `resolved`).
3. **Registration Debugging:** Diagnosed and fixed edge cases in signup validation, duplicate account error handling, and response status codes.
