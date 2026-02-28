# Laravel Docker Boilerplate

A clean Laravel 12 starter kit wrapped in a production-ready Docker environment. Supports dev/production mode switching out of the box.

## Stack

| Service | Image | Port (dev) |
|---------|-------|------------|
| PHP-FPM | `php:8.3-fpm-alpine` | — |
| Nginx | `nginx:alpine` | `8080` |
| MySQL | `mysql:8.0` | `3306` |
| Redis | `redis:7-alpine` | — |

## Getting Started

### Prerequisites
- Docker & Docker Compose
- Git

### Development Setup

```bash
git clone git@github.com:benben4567/laravel-docker-boilerplate.git
cd laravel-docker-boilerplate
./scripts/setup.sh
```

App will be available at **http://localhost:8080**

### Production Setup

```bash
cp .env.production .env   # fill in real credentials
./scripts/setup.sh --prod
```

Or after the first setup:

```bash
./scripts/prod.sh
```

App will be available at **http://localhost:80**

---

## Daily Development

```bash
./scripts/dev.sh              # start containers
docker-compose logs -f        # stream logs
docker-compose exec php sh    # shell into PHP container
docker-compose down           # stop containers
```

### Artisan

```bash
docker-compose exec php php artisan migrate
docker-compose exec php php artisan tinker
docker-compose exec php php artisan optimize:clear
```

### Tests

```bash
docker-compose exec php php artisan test
docker-compose exec php php artisan test --filter=test_method_name
```

Tests run on SQLite in-memory (configured in `phpunit.xml`) — no DB container needed.

### Code Style

```bash
docker-compose exec php ./vendor/bin/pint
```

---

## Environment Files

| File | Purpose |
|------|---------|
| `.env.docker` | Dev template — copy to `.env` for development |
| `.env.production` | Prod template — copy to `.env` for production |
| `.env` | Active env file (gitignored) |

### Configurable Host Ports

To avoid port conflicts, override these in `.env`:

```bash
APP_PORT=8081         # default: 8080
MYSQL_HOST_PORT=3307  # default: 3306
```

---

## Docker Architecture

### Dev vs Production

Docker Compose uses an override pattern:

```
dev   → docker-compose.yml + docker-compose.override.yml  (auto-merged)
prod  → docker-compose.yml + docker-compose.prod.yml      (explicit)
```

| Feature | Development | Production |
|---------|-------------|------------|
| Build stage | `development` | `production` |
| Code mount | bind mount | baked into image |
| `composer install` | on container start (entrypoint) | at build time (`--no-dev`) |
| PHP OPcache | `revalidate_freq=0` | `validate_timestamps=0` |
| `display_errors` | On | Off |
| MySQL port exposed | yes (`$MYSQL_HOST_PORT`) | no |
| Redis port exposed | no | no |
| `restart: unless-stopped` | no | yes |

### Multi-Stage Dockerfile

```
base  ─┬─▶  development   (entrypoint: auto composer install)
       └─▶  production    (COPY code + composer install --no-dev)
```

---

## Database Reset

```bash
./scripts/fresh-db.sh   # drop & recreate DB, re-run migrations + seeders
./scripts/fresh.sh      # full rebuild: down -v, rebuild images, migrate:fresh --seed
```

## Health Check

```bash
./scripts/health-check.sh   # container status, HTTP, DB and Redis connectivity
```

---

## License

MIT
