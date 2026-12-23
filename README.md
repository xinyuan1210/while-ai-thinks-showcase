# while-ai-thinks-showcase

Portfolio showcase repository documenting my contributions to **while ai thinks**, a collaborative full-stack & database web project originally hosted under a teammate's GitHub account.

> **Original Repository:** [https://github.com/Chester-RR/DBMS_Final_project](https://github.com/Chester-RR/DBMS_Final_project)
> **Co-developers:** 蔡承宏, 黃柏淵 (and Shayne C. / `xinyuan1210`)

---

## 1. What It Is

**while ai thinks** is a full-stack team web application featuring user accounts, content posts, and community interaction workflows (likes and moderation reports) backed by a relational database. This showcase repo cleanly summarizes the system architecture, database schema, API design, and my specific engineering contributions without duplicating the entire team codebase.

## 2. What I Built

- **Report API (`POST /api/posts/{id}/report`):** Designed request validation, duplicate-report protection, status tracking (`pending` / `reviewed` / `resolved`), and error handling.
- **Like API (`POST /api/posts/{id}/like`):** Implemented toggle logic, server-side count integrity, and unique constraint handling.
- **Registration Debugging:** Traced and resolved signup validation bugs, duplicate-account conflict responses, and frontend/backend error message mismatches.
- **Documentation & QA:** Authored architecture/ERD diagrams and verified core edge cases across API responses.

## 3. Tech Stack

- **API / Backend:** Node.js (RESTful APIs)
- **Database:** MySQL
- **Docs & Diagrams:** Markdown, Mermaid

## 4. How to Explore / Screenshots

- System Architecture → [`docs/architecture.md`](docs/architecture.md)
- Entity-Relationship Diagram (ERD) → [`docs/erd.md`](docs/erd.md)
- API Specification & Debugging Notes → [`docs/api-overview.md`](docs/api-overview.md)
- Application Screenshots → [`assets/README.md`](assets/README.md)
