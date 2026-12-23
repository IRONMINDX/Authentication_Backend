# Authentication Backend

A reusable authentication and identity-management API built with **FastAPI** and **PostgreSQL**, using a Clean Architecture approach.

The application lives in \`auth_service/\`. Its detailed setup guide, API reference, architecture notes, and development instructions are documented in [auth_service/README.md](auth_service/README.md).

## Overview

This service provides email/password authentication, JWT access tokens, rotating refresh tokens, session management, user profiles, and role-protected administrative operations.

### Tech stack

- **API:** FastAPI
- **Database:** PostgreSQL
- **ORM:** SQLAlchemy 2.0 (async)
- **Migrations:** Alembic
- **Validation and settings:** Pydantic v2 and pydantic-settings
- **Authentication:** JWT with password hashing
- **Testing:** Pytest, HTTPX, and SQLite for isolated integration tests
- **Containerization:** Docker and Docker Compose

## Features

- User registration and login
- Short-lived access tokens and refresh-token rotation
- Refresh-token revocation and session logout
- Password change with session invalidation
- Account lockout and rate limiting for sensitive endpoints
- Role-based access control (\`user\` and \`admin\`)
- User profile management and admin user operations
- Structured API errors, request logging, and security headers
- Async database access and Alembic migrations

## Repository layout

\`\`\`text
Authentication_Backend/
└── auth_service/
    ├── app/
    │   ├── api/             # Versioned HTTP routes
    │   ├── core/            # Configuration and security utilities
    │   ├── db/              # Database setup and sessions
    │   ├── dependencies/    # Dependency injection and auth guards
    │   ├── exceptions/      # Domain exceptions and HTTP handlers
    │   ├── middleware/      # Logging, rate limiting, security headers
    │   ├── models/          # SQLAlchemy models
    │   ├── repositories/    # Data-access layer
    │   ├── schemas/         # Pydantic schemas
    │   ├── services/        # Authentication and user business logic
    │   └── main.py          # FastAPI application factory
    ├── migrations/          # Alembic migrations
    ├── tests/               # Unit and integration tests
    ├── .env.example         # Environment variable template
    ├── Dockerfile
    ├── docker-compose.yml
    ├── requirements.txt
    └── requirements-dev.txt
\`\`\`

## Run with Docker Compose

From the repository root:

\`\`\`bash
cd auth_service
cp .env.example .env
\`\`\`

Set a strong \`SECRET_KEY\` in \`.env\`. Generate one with:

\`\`\`bash
openssl rand -hex 32
\`\`\`

Then start the service:

\`\`\`bash
docker compose up --build
\`\`\`

The API will be available at:

- API: http://localhost:8000
- Interactive API docs: http://localhost:8000/docs
- Health check: http://localhost:8000/health

The Docker image runs database migrations before starting the API.

## Run locally

Requirements: **Python 3.12+** and a running PostgreSQL instance.

\`\`\`bash
cd auth_service

python -m venv .venv
source .venv/bin/activate
\`\`\`

On Windows PowerShell, activate the environment with:

\`\`\`powershell
.venv\Scripts\Activate.ps1
\`\`\`

Install development dependencies and configure the environment:

\`\`\`bash
pip install -r requirements-dev.txt
cp .env.example .env
\`\`\`

Update \`DATABASE_URL\` and \`SECRET_KEY\` in \`.env\`, then run:

\`\`\`bash
alembic upgrade head
uvicorn app.main:app --reload
\`\`\`

## API routes

All versioned routes use the \`/api/v1\` prefix.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | \`/auth/register\` | Register an account |
| POST | \`/auth/login\` | Log in and receive tokens |
| POST | \`/auth/refresh\` | Rotate a refresh token |
| POST | \`/auth/logout\` | Revoke a refresh token |
| POST | \`/auth/logout-all\` | Revoke all sessions for the current user |
| POST | \`/auth/change-password\` | Change the current user's password |
| GET | \`/users/me\` | Get the current user's profile |
| PATCH | \`/users/me\` | Update the current user's profile |
| GET | \`/users\` | List users (admin only) |
| GET | \`/users/{user_id}\` | Get a user (admin only) |
| POST | \`/users/{user_id}/deactivate\` | Deactivate a user (admin only) |
| GET | \`/health\` | Check service health |

See the interactive documentation at \`/docs\` for request schemas and response details. API documentation is disabled automatically in production.

## Run tests

From \`auth_service/\` with the development dependencies installed:

\`\`\`bash
pytest -v
pytest --cov=app --cov-report=term-missing
\`\`\`

The unit and integration tests use isolated test dependencies; the integration suite uses an in-memory SQLite database.

## Configuration

Application settings are loaded from environment variables or the local \`.env\` file. Start with [auth_service/.env.example](auth_service/.env.example).

**Never commit real credentials, database passwords, or production signing keys.** Keep your \`.env\` file out of version control.

## Architecture

The application separates HTTP routing, business logic, and persistence:

\`\`\`text
API routes
    ↓
Services
    ↓
Repositories
    ↓
Database models
\`\`\`

Services contain the authentication and user-management rules; repositories handle data access. This separation keeps business logic easier to test and reuse.

## Current scope

Email verification delivery, email-based password reset, and OAuth/social login are not currently implemented. Rate limiting is process-local; a shared store such as Redis is needed when deploying multiple API replicas. The end-to-end test directory is reserved for full-stack tests.

## Detailed documentation

For the full architecture breakdown, security design, configuration reference, migration commands, endpoint details, and integration guidance, see **[auth_service/README.md](auth_service/README.md)**.
