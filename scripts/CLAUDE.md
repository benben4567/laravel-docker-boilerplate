# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **Laravel Docker boilerplate** — a clean Laravel 12 (PHP 8.2+) installation wrapped in a custom Docker environment, intended as a starting point for new Laravel projects. The `scripts/` directory is the Claude Code working directory, but the Laravel project root is one level up (`../`).

## Architecture

The Docker stack consists of four services defined in `../docker-compose.yml`:

- **php** (`laravel_php`) — PHP-FPM container built from `docker/php/Dockerfile`, mounts the entire project root
- **nginx** (`laravel_nginx`) — Reverse proxy at `http://localhost:8080`, configured in `docker/nginx/default.conf`
- **mysql** (`laravel_mysql`) — MySQL 8.0, credentials loaded from `.env`, data persisted in `mysql_data` volume
- **redis** (`laravel_redis`) — Redis 7, used for cache, sessions, and queues; data persisted in `redis_data` volume

**Key configuration:** In `.env`, database/Redis hosts use Docker service names (`mysql`, `redis`), not `localhost`. The `.env.docker` file is the Docker-specific template; copy it to `.env` when setting up.

Tests use SQLite in-memory (`DB_CONNECTION=sqlite`, `DB_DATABASE=:memory:`) as configured in `phpunit.xml`.

## Common Commands

All Docker commands are run from the project root (`../`). All artisan/composer commands run inside the `php` container.

### Initial Setup
```bash
cd .. && ./scripts/setup.sh   # Builds containers, copies .env.docker → .env, runs migrations
```

### Daily Development
```bash
./scripts/dev.sh              # Start containers (docker-compose up -d)
docker-compose logs -f        # Stream all container logs
docker-compose exec php sh    # Shell into PHP container
docker-compose down           # Stop containers
```

### Running Artisan Commands
```bash
docker-compose exec php php artisan <command>
# Examples:
docker-compose exec php php artisan migrate
docker-compose exec php php artisan tinker
docker-compose exec php php artisan optimize:clear
```

### Testing
```bash
# Run all tests (inside PHP container)
docker-compose exec php php artisan test

# Run a single test file
docker-compose exec php php artisan test tests/Feature/ExampleTest.php

# Run a specific test method
docker-compose exec php php artisan test --filter=test_method_name

# Via composer (also clears config first)
docker-compose exec php composer test
```

### Code Style (Laravel Pint)
```bash
docker-compose exec php ./vendor/bin/pint
docker-compose exec php ./vendor/bin/pint --test   # Dry run
```

### Database Reset
```bash
./scripts/fresh-db.sh    # Removes mysql_data volume, restarts, re-migrates with seeders
./scripts/fresh.sh       # Full rebuild: docker-compose down -v, rebuild images, migrate:fresh --seed
```

### Health Check
```bash
./scripts/health-check.sh    # Checks container status, resource usage, HTTP response, DB and Redis connectivity
```

## Environment Configuration

- `.env.docker` — Docker-specific env template (commit this)
- `.env` — Active env file (gitignored); copy from `.env.docker` for Docker, or `.env.example` for local
- `DB_ROOT_PASSWORD` is required in `.env` for the MySQL container (not in `.env.example`)

## Docker Configuration Notes

- **Nginx** (`docker/nginx/default.conf`) — document root is `public/`. The `/storage` URL is intentionally left accessible to support `php artisan storage:link` for public file serving.
- **PHP** (`docker/php/php.ini`) — `opcache.revalidate_freq = 0` so file changes are detected immediately in development.
- **Dockerfile** (`docker/php/Dockerfile`) — `storage/app/public` is created at build time so `storage:link` works out of the box. The `php.ini` is injected via volume mount in `docker-compose.yml`, not via `COPY` in the Dockerfile.
