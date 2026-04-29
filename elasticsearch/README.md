# Elasticsearch + Kibana + APM Server

Runs Elasticsearch 8.13, Kibana, and APM Server for local development.

## Services

| Service | Image | Port |
|---------|-------|------|
| Elasticsearch | `elasticsearch:8.13.0` | 9200, 9300 |
| Kibana | `kibana:8.13.0` | 5601 |
| APM Server | `apm-server:8.13.2` | 8200 |

## Usage

```bash
docker compose up -d
```

- Elasticsearch: http://localhost:9200
- Kibana: http://localhost:5601
- APM Server: http://localhost:8200

Default Elasticsearch password: `123456`

## APM Server

The APM Server uses `apm-server.docker.yml` for configuration. Update the Elasticsearch host/credentials in that file if needed.
