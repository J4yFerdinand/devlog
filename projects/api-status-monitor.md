# API Status Monitor

## Project Overview

API Status Monitor is a full-stack application for monitoring the availability and response times of HTTP APIs.

The application allows users to register and manage API endpoints, perform manual and automated health checks, and review historical monitoring data through a centralized dashboard.

The project was developed to gain practical experience building a complete application, from frontend and backend implementation to database persistence, automated testing, containerization, operational observability, and deployment preparation.

## Project Goals

- Build a functional full-stack application using modern web technologies.
- Implement automated HTTP endpoint monitoring and health status classification.
- Persist monitoring results and provide historical performance metrics.
- Apply testing practices across frontend, backend, and end-to-end workflows.
- Establish a reproducible Docker-based execution environment.
- Explore deployment constraints while preserving the existing architecture and minimizing recurring infrastructure costs.

## Technology Stack

| Area | Technologies |
|---|---|
| Frontend | React, TypeScript, Vite |
| Backend | Python, FastAPI, HTTPX |
| Database | SQLite |
| Configuration | Pydantic Settings |
| Frontend Testing | Vitest, React Testing Library, Playwright |
| Backend Testing | Pytest |
| Code Quality | Ruff |
| Infrastructure | Docker, Docker Compose, Nginx, Uvicorn |

## Development Journey

The project evolved through several stages, from its initial implementation to its current portfolio-ready state.

### 1. Initial Implementation ─ September 2026

The project began with repository initialization and development environment configuration.

The first implementation focused on the core monitoring functionality:

- HTTP health check execution.
- Endpoint registration and management.
- Health check API operations.
- Initial monitoring dashboard.
- Endpoint status visualization.
- Manual health check execution.

Automated endpoint polling and monitoring interval configuration were subsequently introduced, followed by persistence of the latest endpoint health information.

**Representative commits:**

- `4572aca` — Initialize project.
- `32de61d` — Implement health check engine.
- `39c97ef` — Complete endpoint management.
- `71eb453` — Implement endpoint polling.
- `7519cb0` — Persist current endpoint health.

### 2. Persistence, Historical Metrics & Testing ─ October 2026

Development expanded beyond current endpoint status to include persistent monitoring history and historical performance information.

SQLite was introduced to store endpoint information and health check records.

The application subsequently gained:

- Health check history.
- Endpoint uptime metrics.
- Historical response time statistics.
- Improved frontend loading and error states.
- Backend unit and integration tests.
- Frontend component tests.
- End-to-end testing infrastructure.

The end-to-end testing milestone was completed on November 4, 2026.

**Representative commits:**

- `774f20e` — Integrate SQLite persistence.
- `15c0510` — Add endpoint health check history.
- `843aba6` — Add endpoint uptime metrics.
- `1351a27` — Add historical response time metrics.
- `cb016d7` — Add backend unit tests.
- `2165412` — Add backend integration tests.
- `fef437d` — Add frontend test coverage.
- `427fe7f` — Complete end-to-end testing milestone.

### 3. Containerization & Deployment Preparation ─ November 2026

The project was prepared for production-like execution using Docker and Docker Compose.

The frontend and backend were separated into independent services:

- The React application is built and served through Nginx.
- The FastAPI backend runs through Uvicorn.
- SQLite data is persisted through a named Docker volume.

Environment configuration and production build preparation were also introduced.

The local Docker environment was validated, including persistence across container restarts and recreations.

**Representative commits:**

- `cb0ae1e` — Add Docker configuration.
- `3433a81` — Add environment configuration.
- `1d2dcca` — Prepare production build and configuration.
- `bdec0db` — Document deployment status and constraints.

### 4. Operational Observability ─ November 2026

The backend was extended with additional operational diagnostics.

This stage introduced:

- Centralized application logging.
- Application liveness and readiness diagnostics.
- Database connectivity checks through the readiness endpoint.
- Application metrics exposed in Prometheus text format.

These additions provide greater visibility into application behavior and monitoring activity.

**Representative commits:**

- `1635a24` — Add centralized logging.
- `3897c96` — Add health readiness diagnostics.
- `f9b4707` — Add application metrics.

### 5. Documentation & Portfolio Preparation ─ November-December 2026

The final development stage focused on consolidating the project's technical documentation and presentation.

Work included:

- Improving the main README.
- Documenting the application architecture.
- Recording technical and architectural decisions.
- Adding application screenshots.
- Updating the documented project structure.
- Preparing the project case study.

**Representative commits:**

- `5fdc182` — Improve project README.
- `02ac28f` — Add architecture documentation.
- `ce34a12` — Add project screenshots.
- `54badd9` — Add technical decisions documentation.
- `b94456c` — Update project structure in README.
- `5e7c66b` — Add project case study.

## Key Engineering Decisions

Several decisions shaped the current implementation:

### SQLite for Persistent Storage

SQLite was selected to provide relational persistence without requiring a separate database server.

This choice reduces infrastructure complexity and supports the project's zero-recurring-cost objective.

### Direct SQL Instead of an ORM

The backend uses Python's built-in SQLite support and explicit SQL queries.

This keeps persistence operations straightforward and avoids introducing an additional abstraction for the application's relatively small data model.

### Asynchronous Background Monitoring

Automated monitoring runs as an asynchronous background task managed through FastAPI's application lifespan.

This integrates monitoring startup and shutdown with the backend application lifecycle.

### In-Memory Application Metrics

Operational counters and duration measurements are maintained in memory and exposed through `/metrics`.

Historical health check records remain independently persisted in SQLite.

### Docker-Based Service Separation

Docker Compose orchestrates separate frontend and backend services.

Nginx serves the compiled frontend, while Uvicorn runs the FastAPI application.

These decisions prioritize simplicity, maintainability, and minimal operational overhead.

## Technical Challenges

The project involved several areas requiring engineering consideration:

- Implementing asynchronous HTTP checks and handling network failures.
- Maintaining consistent endpoint health information across manual and automated checks.
- Persisting historical monitoring data while preserving records after endpoint deletion.
- Calculating uptime and response time statistics from historical results.
- Managing background monitoring through the application lifecycle.
- Providing operational diagnostics without introducing additional infrastructure.
- Preserving SQLite persistence in the containerized environment.
- Evaluating external hosting options against cost, registration, and storage requirements.

The technical documentation records the corresponding implementation details and architectural trade-offs.

## Testing & Quality

Testing was incorporated throughout development.

The project incorporates the following testing and quality practices:

- Backend unit tests with Pytest.
- Backend integration tests with Pytest.
- Frontend tests with Vitest and React Testing Library.
- End-to-end tests with Playwright.
- Backend linting with Ruff.
- Frontend linting and production build validation.

The end-to-end testing milestone was completed on November 4, 2026.

## Deployment Constraints

The initial external production deployment remains paused.

The deployment strategy requires:

- Zero recurring infrastructure cost.
- Registration without a credit or debit card.
- Compatibility with the existing Docker-based architecture.
- Persistent storage compatible with SQLite.
- No mandatory paid upgrades or commitments.

Oracle Cloud Infrastructure Always Free was evaluated, but its registration requirements prevented proceeding without a payment card.

Hugging Face Spaces was also evaluated but did not satisfy the current persistent Docker hosting requirements.

Rather than introducing an external database or changing essential application components solely to accommodate an unsuitable hosting provider, the project retains its existing architecture.

Milestone 33 remains paused until a compatible hosting option can be identified and verified.

## Lessons Learned

The development process provided practical experience in several areas:

- Building and integrating a React and TypeScript frontend with a FastAPI backend.
- Designing HTTP health checks and asynchronous monitoring workflows.
- Working with relational persistence through SQLite and explicit SQL.
- Collecting and presenting historical performance metrics.
- Implementing unit, integration, and end-to-end testing.
- Containerizing separate application services with Docker Compose.
- Introducing application logging, health diagnostics, and operational metrics.
- Documenting architectural decisions and their technical consequences.
- Evaluating deployment infrastructure against real operational constraints.

An important outcome was learning to distinguish between technical readiness and deployment readiness. A working application and a validated containerized environment do not automatically guarantee that an external hosting provider satisfies the project's operational requirements.

## Current Status

- **Core Development & Portfolio Preparation:** Completed
- **External Deployment:** Paused

The application currently has:

- A functional React and FastAPI implementation.
- Automated and manual HTTP health checks.
- SQLite persistence and historical monitoring metrics.
- Frontend, backend, and end-to-end testing infrastructure.
- Docker-based production-like execution.
- Centralized logging and operational diagnostics.
- Technical documentation and a project case study.

The existing architecture remains unchanged while a suitable external hosting option is pending.

## Future Direction

Potential future improvements include:

- Resume external deployment when a compatible hosting provider is available.
- Continue refining the portfolio presentation and technical documentation.
- Evaluate additional monitoring capabilities as concrete project requirements emerge.
- Reassess infrastructure and persistence options if future scalability requirements justify architectural changes.

These are potential directions rather than commitments for the current milestone.

## References

- [Project Repository](https://github.com/J4yFerdinand/api-status-monitor)
- `README.md` — Project overview, features, setup, and execution.
- `docs/architecture.md` — Application architecture and component responsibilities.
- `docs/decisions.md` — Technical decisions and their consequences.
- `docs/case-study.md` — Project case study.
- Git commit history — Development milestones and implementation records.
