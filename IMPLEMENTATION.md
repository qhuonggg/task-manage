---

# DevOps Implementation Report

## Project Overview

This implementation covers the six DevOps project tasks, including local development, continuous integration, security analysis, Docker containerization, cloud deployment, continuous deployment and monitoring.

### Project Resources

| Resource | Link |
|---|---|
| Source repository | [GitHub Repository](https://github.com/qhuonggg/task-manage) |
| Live application | [Frontend](https://huong-task-manage-frontend.onrender.com) |
| Backend API | [Health Endpoint](https://huong-task-manage-backend.onrender.com/api/health) |
| CI/CD workflows | [GitHub Actions](https://github.com/qhuonggg/task-manage/actions) |
| Container images | [GitHub Packages](https://github.com/qhuonggg?tab=packages) |
| Production release | [v1.0.1](https://github.com/qhuonggg/task-manage/tree/v1.0.1) |

## Task 1 — Local Application Setup

The application was configured and tested in a Windows development environment using Node.js, npm and Docker.

- Node.js: 26.14.0
- npm: 11.20.0
- Docker: 28.5.1
- PostgreSQL: 16
- Local database port: 5436
- Backend port: 5000
- Frontend port: 5173

Environment variables were configured separately for the backend and frontend. PostgreSQL was started in a Docker container, and the database connection and application functionality were verified.

### Local Quality Checks

| Check | Result |
|---|---|
| Backend linting | Passed |
| Frontend linting | Passed |
| Backend tests | 2 passed |
| Frontend tests | 1 passed |
| Backend production build | Passed |
| Frontend production build | Passed |
| Backend statement coverage | 29.33% |
| Backend line coverage | 30% |

The existing automated tests passed successfully. However, the current test suite provides limited coverage, particularly for authentication and task management controllers.

## Task 2 — Continuous Integration

A GitHub Actions workflow was implemented in `.github/workflows/ci.yml`.

The pipeline runs automatically on pushes and pull requests targeting the main branch. It also supports version-tagged releases.

The workflow includes dependency installation, backend and frontend linting, automated tests, production builds and dependency security checks. A PostgreSQL service container is available during CI execution.

All required linting, testing and build steps completed successfully.

**Evidence:** [Successful CI Pipeline](https://github.com/qhuonggg/task-manage/actions/runs/46793311448)

## Task 3 — Security

GitHub CodeQL default setup was enabled for automated JavaScript and TypeScript security analysis.

The CI pipeline also includes:

- `npm outdated` for dependency version analysis.
- `npm audit` for known dependency vulnerabilities.

Dependency remediation reduced the initial number of reported npm vulnerabilities from 12 to 1. Following the updates, all tests, linting checks and production builds continued to pass.

### Known Security Findings

| Finding | Severity | Status |
|---|---|---|
| cross-spawn command injection vulnerability | Critical | Open |
| Missing rate limiting in authentication routes | High | Open |
| Missing rate limiting in task routes | High | Open |

Dependency security checks are configured to report findings without blocking the remaining CI steps.

Security scanning is operational, but the application should not be considered vulnerability-free. Further remediation and expanded security testing are recommended before unrestricted production use.

**Evidence:**

- [Successful CodeQL Analysis](https://github.com/qhuonggg/task-manage/actions/runs/46793311014)
- [Code Scanning Alerts](https://github.com/qhuonggg/task-manage/security/code-scanning)

## Task 4 — Docker Containers

Separate multi-stage Dockerfiles were implemented for the backend and frontend.

The backend uses Node.js, compiled TypeScript and production dependencies. It runs as a non-root user and includes the SQL schema required for database initialization.

The frontend is compiled into static production assets and served using Nginx instead of the Vite development server. Nginx also proxies API requests to the backend container.

A shared `.dockerignore` excludes unnecessary files, local dependencies, build artifacts and environment secrets from both Docker build contexts.

Docker Compose manages three services:

- PostgreSQL database with persistent storage.
- Node.js backend API.
- Nginx frontend.

### Running the Containerized Application

Create a root `.env` file containing locally generated secrets:

```dotenv
POSTGRES_PASSWORD=your-local-database-password
JWT_SECRET=your-generated-jwt-secret
```

Start the services:

```bash
docker compose up -d --build
```

Check container status:

```bash
docker compose ps
```

Local container endpoints:

- Frontend: http://localhost:8081
- Backend health: http://localhost:5001/api/health
- Proxied health endpoint: http://localhost:8081/api/health

Stop the services:

```bash
docker compose down
```

The containerized application was tested successfully, including registration, login, task creation, editing and deletion.

### Automated Image Publishing

The `.github/workflows/docker.yml` workflow automatically builds both application images and publishes them to GitHub Container Registry.

Public container images:

```bash
docker pull ghcr.io/qhuonggg/task-manage-backend:latest
docker pull ghcr.io/qhuonggg/task-manage-frontend:latest
```

The workflow supports main-branch builds, pull-request validation and version-tagged releases.

**Evidence:** [Successful Docker Build and Publish](https://github.com/qhuonggg/task-manage/actions/runs/46789328912)

## Task 5 — Deployment to Render.com

The application follows Path 1: manual service provisioning with an automated continuous deployment workflow.

Three services were configured on Render:

| Service | Configuration |
|---|---|
| Database | Managed PostgreSQL 18 |
| Backend | Node.js Web Service |
| Frontend | Static Site |

All services were configured in the Frankfurt region where applicable.

The backend uses the internal PostgreSQL connection URL. Database credentials, JWT secrets and deployment hook URLs are managed through environment variables and GitHub repository secrets.

Database schema initialization was enabled during the initial deployment. After successful initialization, `DB_SYNC` was changed to `false`.

### Continuous Deployment

Automatic deployment was disabled for the backend and frontend in Render.

The GitHub Actions deployment job runs only when a version tag beginning with `v` is pushed and the required CI quality checks have passed.

Deployment hooks are stored as GitHub Actions secrets:

- `RENDER_BACKEND_DEPLOY_HOOK`
- `RENDER_FRONTEND_DEPLOY_HOOK`

The initial `v1.0.0` release exposed a YAML formatting issue in the deployment workflow. The workflow was corrected, and a subsequent `v1.0.1` release completed successfully.

Both Render services were verified following the successful release deployment. Registration, authentication and task management were also tested in the deployed application.

**Evidence:**

- [Successful Release Deployment](https://github.com/qhuonggg/task-manage/actions/runs/46793540975)
- [Production Release v1.0.1](https://github.com/qhuonggg/task-manage/tree/v1.0.1)
- [Live Application](https://huong-task-manage-frontend.onrender.com)

## Task 6 — Monitoring

Render backend health monitoring was configured using the `/api/health` endpoint.

Email notifications were enabled for deployment and service failures using Render's notification settings.

The deployed application and health monitoring configuration were verified.

**Health endpoint:** https://huong-task-manage-backend.onrender.com/api/health

## Final Verification

| Verification | Result |
|---|---|
| Local application | Passed |
| Backend and frontend quality checks | Passed |
| Automated CI pipeline | Passed |
| CodeQL security scanning | Operational |
| Dependency vulnerability scanning | Operational |
| Local Docker application | Passed |
| Public container image publishing | Passed |
| Render application deployment | Passed |
| Release-based continuous deployment | Passed |
| Backend health monitoring | Configured |
| Failure notifications | Enabled |

All six project tasks have been implemented. Optional Docker Compose orchestration and public container image publishing have also been completed.

Remaining improvement areas include remediation of the identified security vulnerabilities, implementation of API rate limiting and expansion of automated test coverage.