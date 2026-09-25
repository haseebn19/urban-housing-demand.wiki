# System Architecture

## Overview

Urban Housing Demand is a full-stack web application with four main components:

```mermaid
graph LR
    Browser -->|Requests| Frontend
    Frontend -->|API Calls| Backend
    Backend -->|Queries| Database
    ExternalAPI[External API] -->|Data| Ingestor
    Ingestor -->|Stores| Database
```

## Components

### Frontend (React + TypeScript + Vite)

- **Purpose:** Interactive data visualization
- **Key Libraries:** Chart.js, React 18, Vite
- **Features:** Dark/light theme, responsive charts

### Backend (Spring Boot)

- **Purpose:** REST API for housing and labour data
- **Package:** `io.github.haseebn19.uhd`
- **Key Features:** DTOs, global exception handling, Swagger docs
- **Port:** 8080

### Database (MariaDB)

- **Purpose:** Data persistence
- **Tables:** housing_starts_completions, housing_under_construction, apartment_starts, apartment_completions, labour_market
- **Port:** 3306

### Ingestor (Python)

- **Purpose:** Fetch data from external APIs and populate database
- **Features:** Retries the database connection, keeps the seed data when there is no API key, and only queries known table names

## Sequence Diagrams

### User Request Flow

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Backend
    participant Database

    User->>Frontend: Navigate to page
    Frontend->>Backend: GET /api/housing/...
    Backend->>Database: SQL Query
    Database-->>Backend: Result set
    Backend-->>Frontend: JSON response
    Frontend-->>User: Render chart
```

### Data Ingestion Flow

```mermaid
sequenceDiagram
    participant Ingestor
    participant ExternalAPI as External API
    participant Database

    Ingestor->>ExternalAPI: Fetch housing data
    ExternalAPI-->>Ingestor: JSON response
    Ingestor->>Database: INSERT/UPDATE records
```

## Docker Services

Ports are the ones `compose.yaml` publishes for local use. In `compose.deploy.yaml`, only the SWAG reverse proxy is reachable, on ports 80 and 443.

| Service | Image | Ports |
|---------|-------|-------|
| frontend | nginx (built with Node 24) | 3000 |
| backend | Eclipse Temurin 21 | 8080 |
| database | MariaDB 10.11 | 3306 |
| ingestor | Python 3.12 | None |
