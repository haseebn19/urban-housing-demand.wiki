# Getting Started

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (Windows, macOS, or Linux)
- Git

## Installation

```bash
git clone https://github.com/haseebn19/urban-housing-demand.git
cd urban-housing-demand
```

Copy `.env.example` to `.env` and set `DB_PASSWORD` in it (see [Environment Variables](#environment-variables)), then start every service:

```bash
docker compose up -d
```

## Access the Application

| Service | URL |
|---------|-----|
| Frontend | `http://localhost:3000` |
| Backend API | `http://localhost:8080` |
| API Docs (Swagger) | `http://localhost:8080/api/docs.html` |

## Basic Commands

```bash
# Start application
docker compose up -d

# Stop application
docker compose down

# View logs
docker compose logs -f

# Run all tests
docker compose -f compose.test.yaml up --build

# Rebuild after changes
docker compose up -d --build
```

## Environment Variables

Docker Compose reads these from `.env`.

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `DB_PASSWORD` | **Yes** | _(none)_ | Database password |
| `DB_DATABASE` | No | urban_housing_demand | Database name |
| `DB_USER` | No | root | Database user |
| `API_KEY` | No | _(empty)_ | Key for the external data API. Without it, the ingestor keeps the seed data. |
| `DOMAIN_URL` | For deployment | _(none)_ | Domain that `compose.deploy.yaml` gets an HTTPS certificate for |
| `STAGING` | No | false | `true` uses Let's Encrypt's test certificates while setting up a deployment |
