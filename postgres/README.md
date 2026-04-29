# PostgreSQL + pgAdmin

Runs PostgreSQL 16 with a pgAdmin web interface for local development.

## Services

| Service | Image | Port |
|---------|-------|------|
| PostgreSQL | `postgres:16` | 5432 |
| pgAdmin | `dpage/pgadmin4` | 5050 |

## Usage

```bash
docker compose up -d
```

pgAdmin is available at http://localhost:5050
- Email: `admin@local.host`
- Password: `superuser`

## Configuration

Copy `.env` and adjust the `ENVIRONMENT` variable as needed (used in container names).
