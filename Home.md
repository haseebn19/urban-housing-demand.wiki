# Urban Housing Demand

Urban Housing Demand visualizes housing and labour market data for Toronto and Hamilton, Ontario. This wiki covers setup, architecture, the API, and the database.

## Quick Links

- [Getting Started](Getting-Started)
- [Architecture](Architecture)
- [API Reference](API-Reference)
- [Database Schema](Database-Schema)
- [Development Guide](Development-Guide)

## Features

- **Housing Data Visualization**: Track housing starts and completions over time
- **Completion Ratios**: Compare completion rates between cities
- **Labour Market Analysis**: View occupation and family type distributions
- **Immigration Trends**: Monitor immigration patterns
- **Dark/Light Theme**: Follows the system setting until you switch it in the navigation bar

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React 18, TypeScript, Vite, Chart.js |
| Backend | Spring Boot 3.5, Java 21 |
| Database | MariaDB/MySQL |
| Ingestor | Python 3.12 |
| DevOps | Docker, GitHub Actions |
