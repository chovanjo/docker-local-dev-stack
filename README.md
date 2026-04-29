# Docker Local Dev Stack

A collection of Docker Compose setups for local development environments.

## Stacks

| Stack | Services | Ports |
|-------|----------|-------|
| [postgres](./postgres) | PostgreSQL 16 + pgAdmin | 5432, 5050 |
| [elasticsearch](./elasticsearch) | Elasticsearch + Kibana + APM Server | 9200, 5601, 8200 |
| [wordpress](./wordpress) | WordPress + MySQL | 8080 |
| [cordova](./cordova) | Cordova 12 + Android SDK build environment | — |

## Usage

Each stack is independent. Navigate to the desired stack folder and start it:

```bash
cd postgres
docker compose up -d
```

```bash
cd elasticsearch
docker compose up -d
```

```bash
cd wordpress
docker compose up -d
```

```bash
cd cordova
docker build -t my-cordova .
```

## Requirements

- [Docker](https://www.docker.com/get-started)
- [Docker Compose](https://docs.docker.com/compose/install/) (included in Docker Desktop)
