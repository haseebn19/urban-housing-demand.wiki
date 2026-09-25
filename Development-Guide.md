# Development Guide

## Project Structure

```text
urban-housing-demand/
+-- frontend/                 React, TypeScript, and Vite
|   +-- __mocks__/            Stand-in chart components for the tests
|   +-- src/
|   |   +-- components/       UI components and charts
|   |   +-- hooks/            Chart data loading and shared chart options
|   |   +-- services/         API client and response types
|   |   +-- utils/            Chart data helpers
|   |   +-- chartSetup.ts     Registers the Chart.js parts the charts use
|   |   +-- tests/            Vitest tests
|   +-- Dockerfile
+-- backend/                  Spring Boot
|   +-- src/main/java/io/github/haseebn19/uhd/
|   |   +-- controllers/      REST controller and error handling
|   |   +-- housing/          Service, plus dao/, dto/, and models/
|   +-- Dockerfile
+-- database/
|   +-- scripts/setup.sql     Schema and seed data
+-- ingestor/                 Python
|   +-- database.py           How each dataset is stored, API fetching, and upserts
|   +-- ingestor.py           Runs the import for every dataset
|   +-- tests/
+-- compose.yaml              Runs the app
+-- compose.test.yaml         Runs every test suite
+-- compose.deploy.yaml       Production setup behind the SWAG reverse proxy
```

## Running Tests

All tests run in Docker containers (no local installation needed):

```bash
docker compose -f compose.test.yaml up --build
```

This runs:
- Frontend: ESLint, Prettier, and TypeScript, then Vitest and React Testing Library
- Backend: Checkstyle, the Spotless formatting check, then JUnit 5 and Mockito tests against an in-memory H2 database
- Ingestor: the Ruff lint and format checks, then pytest

## Formatting

| Part | Check | Fix |
|------|-------|-----|
| Frontend | `npm run format:check` | `npm run format` (Prettier) |
| Backend | `./gradlew spotlessCheck` | `./gradlew spotlessApply` (google-java-format, AOSP style) |
| Ingestor | `ruff format --check .` | `ruff format .` |

## Adding New Features

### Frontend Chart

1. Add the API function and response type in `frontend/src/services/housingService.ts`
2. Create the component in `frontend/src/components/`: load the data with `useChartData`, build the chart data from the rows, and wrap the chart in `ChartCard`
3. Add tests to `frontend/src/tests/Charts.test.tsx`, which checks what each chart would plot
4. Import it in `App.tsx`

### Backend Endpoint

1. Add DTO in `backend/src/main/java/io/github/haseebn19/uhd/housing/dto/`
2. Add method to `HousingService` interface
3. Implement in `HousingServiceImpl`
4. Add endpoint in `HousingController`
5. Add tests

### Ingestor Dataset

Add a `Table` to `TABLES` in `ingestor/database.py`, listing each column with the API field it comes from. The insert query is built from that list.

### Database Changes

1. Update `database/scripts/setup.sql`
2. Update the table in `ingestor/database.py`. If the API needs the new column, map it in the entity in `backend/src/main/java/io/github/haseebn19/uhd/housing/models/`; the entities map only the columns the API uses
3. `setup.sql` only runs when the database is first created, so remove the database volume and rebuild. This deletes the stored data:

```bash
docker compose down -v
docker compose up -d --build
```

## Debugging

### View Logs

```bash
# All services
docker compose logs -f

# Specific service
docker compose logs -f backend
```

### Access Container Shell

```bash
docker compose exec backend bash
docker compose exec frontend sh
```

### Database Access

```bash
docker compose exec database sh -c 'mariadb -u root -p"$MYSQL_ROOT_PASSWORD" "$MYSQL_DATABASE"'
```

## CI/CD

GitHub Actions runs on every push and pull request:

1. **Lint**: ESLint, Prettier, and TypeScript for the frontend; Checkstyle and Spotless for the backend; Ruff for the ingestor
2. **Test**: Vitest, JUnit, and pytest
3. **Build**: the frontend bundle, the backend jar, and the Docker images

See `.github/workflows/ci.yml`
