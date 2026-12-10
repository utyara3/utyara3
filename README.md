
# utyara3

Backend developer (Go, Python). Software Engineering student. 

## Projects

### [go-users-api](https://github.com/utyara3/go-users-api)
REST API for user management written in Go (`net/http` stdlib, no frameworks) with PostgreSQL (`pgxpool`) and Nginx as a reverse proxy. Includes unit tests with fake repositories, integration tests, graceful shutdown, and a multi-stage Docker Compose setup.

### [LeaderboardAPI](https://github.com/utyara3/LeaderboardAPI)
Async leaderboard service built with FastAPI, PostgreSQL, and Redis. Supports JWT auth with refresh token rotation, flexible JSONB schemas for custom game metrics, optimistic score locking, and Redis-based rate limiting.

### [admission-data-api](https://github.com/utyara3/admission-data-api)
Service that scrapes university admission lists and serves them via a unified FastAPI interface. Uses PostgreSQL, Redis caching, and Celery background workers, with a plugin-like scraper architecture so parsers for new universities can be added independently.

## Stack

- **Languages:** Go, Python
- **Backend:** Go stdlib (`net/http`), FastAPI, Celery
- **Data & Cache:** PostgreSQL, Redis, SQLAlchemy, Alembic
- **Infra & Tools:** Docker, Docker Compose, Nginx, Nix, Linux, Git
