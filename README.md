# while-ai-thinks-showcase

Portfolio showcase repository documenting my contributions to **while ai thinks**, a collaborative full-stack & database web project originally hosted under a teammate's GitHub account.

> **Original Repository:** *\[Add teammate's GitHub repo URL here\]*
> **Co-developers:** *\[Teammate 1\]*, *\[Teammate 2\]*, *\[Teammate 3\]* (and Shayne C. / `xinyuan1210`)

---

## 1. What It Is

**while ai thinks** is a full-stack team web application featuring user accounts, content posts, and community interaction workflows (likes and moderation reports) backed by a relational database. This showcase repo cleanly summarizes the system architecture, database schema, API design, and my specific engineering contributions without duplicating the entire team codebase.

## 2. What I Built

- **Report API (`POST /api/posts/{id}/report`):** Designed request validation, duplicate-report protection, status tracking (`pending` / `reviewed` / `resolved`), and error handling.
- **Like API (`POST /api/posts/{id}/like`):** Implemented toggle logic, server-side count integrity, and unique constraint handling.
- **Registration Debugging:** Traced and resolved signup validation bugs, duplicate-account conflict responses, and frontend/backend error message mismatches.
- **Documentation & QA:** Authored architecture/ERD diagrams and verified core edge cases across API responses.

## 3. Tech Stack

- **API / Backend:** RESTful APIs *(fill in exact framework, e.g., Node.js/Express or Flask/Django)*
- **Database:** Relational Database *(fill in exact engine, e.g., PostgreSQL / MySQL / SQLite)*
- **Docs & Diagrams:** Markdown, Mermaid

## 4. How to Explore / Screenshots

- System Architecture → [`docs/architecture.md`](docs/architecture.md)
- Entity-Relationship Diagram (ERD) → [`docs/erd.md`](docs/erd.md)
- API Specification & Debugging Notes → [`docs/api-overview.md`](docs/api-overview.md)
- Application Screenshots → [`assets/README.md`](assets/README.md)

*Note: Please update the bracketed placeholders (original repo URL, co-developer names, exact framework/DB engine, and screenshots) before making this repository public.*
