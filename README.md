# CloudVideo 95

A retro-styled video cloud storage web application with unlimited storage capacity. Upload videos without authentication, manage them in dedicated session directories, and convert/download videos in multiple formats. The interface is inspired by Windows 95, with playback features including Picture-in-Picture mode.

## Tech Stack

- **Language:** Python 3.11
- **Web Framework:** FastAPI
- **Database:** PostgreSQL
- **Cache / Broker:** Redis
- **Object Storage:** AWS S3 (unlimited)
- **Task Queue:** Celery
- **Containerization:** Docker
- **Orchestration:** Kubernetes

## Prerequisites

- Python 3.11
- Poetry (for dependency management)
- Docker (and Docker Compose for local services)

## Setup Instructions

```bash
# 1. Install dependencies
poetry install

# 2. Configure environment variables
cp .env.example .env

# 3. Start local supporting services (PostgreSQL, Redis, etc.)
docker-compose up -d

# 4. Apply database migrations
poetry run alembic upgrade head

# 5. Run the API server
poetry run uvicorn app.main:app --reload
```

## Development

### Testing

```bash
# Run the full test suite
poetry run pytest

# Run with coverage report
poetry run pytest --cov=app --cov-report=term-missing
```

### Linting

```bash
# Lint the codebase with Ruff
poetry run ruff check .

# Type-check with mypy
poetry run mypy app
```

### Formatting

```bash
# Format code with Black
poetry run black .

# Auto-fix lint issues with Ruff
poetry run ruff check --fix .
```

## Architecture Overview

CloudVideo 95 is built around a clean separation between the backend API and the retro-styled frontend client:

- **Backend (FastAPI):** Exposes REST endpoints for video upload, listing, conversion, and download. Validates inputs, manages session-scoped storage directories, and coordinates background work.
- **Frontend:** Windows 95-inspired web interface delivering uploads, browsing, playback (including Picture-in-Picture), and downloads.
- **Asynchronous Video Processing (Celery):** Long-running operations - format conversion, thumbnail generation, cleanup - are offloaded to Celery workers backed by Redis as the broker, keeping API responses fast.
- **Unlimited S3 Storage:** Videos and converted renditions are stored in AWS S3. The bucket scales without capacity limits, and lifecycle rules manage retention for converted artifacts.
- **PostgreSQL:** Stores video metadata, conversion job state, and session-related records. Schema changes are managed with Alembic migrations.
- **Authentication-Optional:** Users are not required to create accounts. Each session gets its own isolated directory keyed by an opaque session identifier.
