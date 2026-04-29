# WordPress + MySQL

Runs WordPress with a MySQL database for local development.

## Services

| Service | Image | Port |
|---------|-------|------|
| WordPress | `wordpress` | 8080 |
| MySQL | `mysql` | — (internal) |

## Usage

```bash
docker compose up -d
```

WordPress is available at http://localhost:8080

Default credentials (DB):
- Database: `wordpress`
- User: `wordpress`
- Password: `123456`

WordPress files are persisted in the local `./wordpress/` directory.
