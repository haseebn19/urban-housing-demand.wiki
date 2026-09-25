# Database Schema

## ER Diagram

```mermaid
erDiagram
    housing_starts_completions {
        int id PK
        year year
        tinyint month
        varchar city
        int singles_starts
        int semis_starts
        int row_starts
        int apt_other_starts
        int total_starts
        int singles_complete
        int semis_complete
        int row_complete
        int apt_other_complete
        int total_complete
        timestamp last_updated
    }

    housing_under_construction {
        int id PK
        year year
        tinyint month
        varchar city
        int singles_starts
        int semis_starts
        int row_starts
        int apt_other_starts
        int total_starts
        timestamp last_updated
    }

    apartment_starts {
        int id PK
        year year
        tinyint month
        varchar city
        int struct_15
        int units_15
        int struct_619
        int units_619
        int struct_2049
        int units_2049
        int struct_5099
        int units_5099
        int struct_100199
        int units_100199
        int struct_200_plus
        int units_200_plus
        int total_structure
        int total_units
        timestamp last_updated
    }

    apartment_completions {
        int id PK
        year year
        tinyint month
        varchar city
        int struct_15
        int units_15
        int struct_619
        int units_619
        int struct_2049
        int units_2049
        int struct_5099
        int units_5099
        int struct_100199
        int units_100199
        int struct_200_plus
        int units_200_plus
        int total_structure
        int total_units
        timestamp last_updated
    }

    labour_market {
        int rec_num PK
        int survyear
        tinyint survmnth
        int lfsstat
        int prov
        int cma
        int age_12
        int age_6
        int sex
        int marstat
        int educ
        int mjh
        int everwork
        int ftptlast
        int cowmain
        int immig
        int NAICS_21
        int NOC_10
        int NOC_43
        float HRLYEARN
        int UNION
        int PERMTEMP
        int ESTSIZE
        int FIRMSIZE
        int DURUNEMP
        int FLOWUNEM
        int SCHOOLN
        int EFAMTYPE
        float FINALWT
        timestamp last_updated
    }
```

## Tables

### housing_starts_completions

Primary table for housing starts and completions data.

| Column | Type | Description |
|--------|------|-------------|
| `id` | INT | Primary key (auto-increment) |
| `year` | YEAR | Year of data |
| `month` | TINYINT | Month (1-12) |
| `city` | VARCHAR(100) | Toronto or Hamilton |
| `singles_starts` | INT | Single-family housing starts |
| `semis_starts` | INT | Semi-detached housing starts |
| `row_starts` | INT | Row housing starts |
| `apt_other_starts` | INT | Apartment/other starts |
| `total_starts` | INT | Total housing starts |
| `singles_complete` | INT | Single-family completions |
| `semis_complete` | INT | Semi-detached completions |
| `row_complete` | INT | Row housing completions |
| `apt_other_complete` | INT | Apartment/other completions |
| `total_complete` | INT | Total completions |
| `last_updated` | TIMESTAMP | Last update time |

### housing_under_construction

Tracks housing units currently under construction.

| Column | Type | Description |
|--------|------|-------------|
| `id` | INT | Primary key (auto-increment) |
| `year` | YEAR | Year of data |
| `month` | TINYINT | Month (1-12) |
| `city` | VARCHAR(100) | Toronto or Hamilton |
| `singles_starts` | INT | Single-family under construction |
| `semis_starts` | INT | Semi-detached under construction |
| `row_starts` | INT | Row housing under construction |
| `apt_other_starts` | INT | Apartment/other under construction |
| `total_starts` | INT | Total under construction |
| `last_updated` | TIMESTAMP | Last update time |

### apartment_starts / apartment_completions

Apartment data by unit size ranges. Both tables share the same schema.

| Column | Type | Description |
|--------|------|-------------|
| `id` | INT | Primary key (auto-increment) |
| `year` | YEAR | Year of data |
| `month` | TINYINT | Month (1-12) |
| `city` | VARCHAR(100) | Toronto or Hamilton |
| `struct_15` | INT | Structures with 1-5 units |
| `units_15` | INT | Units in 1-5 structures |
| `struct_619` | INT | Structures with 6-19 units |
| `units_619` | INT | Units in 6-19 structures |
| `struct_2049` | INT | Structures with 20-49 units |
| `units_2049` | INT | Units in 20-49 structures |
| `struct_5099` | INT | Structures with 50-99 units |
| `units_5099` | INT | Units in 50-99 structures |
| `struct_100199` | INT | Structures with 100-199 units |
| `units_100199` | INT | Units in 100-199 structures |
| `struct_200_plus` | INT | Structures with 200+ units |
| `units_200_plus` | INT | Units in 200+ structures |
| `total_structure` | INT | Total structures |
| `total_units` | INT | Total units |
| `last_updated` | TIMESTAMP | Last update time |

### labour_market

Labour force survey data for economic analysis.

| Column | Type | Description |
|--------|------|-------------|
| `rec_num` | INT | Primary key (record number from the survey) |
| `survyear` | INT | Survey year |
| `survmnth` | TINYINT | Survey month (1-12) |
| `lfsstat` | INT | Labour force status |
| `prov` | INT | Province code |
| `cma` | INT | Census Metropolitan Area code |
| `age_12` | INT | Age group (12-category) |
| `age_6` | INT | Age group (6-category) |
| `sex` | INT | Sex |
| `marstat` | INT | Marital status |
| `educ` | INT | Education level |
| `mjh` | INT | Multiple job holder |
| `everwork` | INT | Ever worked |
| `ftptlast` | INT | Full-time/part-time status |
| `cowmain` | INT | Class of worker (main job) |
| `immig` | INT | Immigration status |
| `NAICS_21` | INT | Industry code (NAICS) |
| `NOC_10` | INT | Occupation code (broad, 10-category) |
| `NOC_43` | INT | Occupation code (detailed, 43-category) |
| `HRLYEARN` | FLOAT | Hourly earnings |
| `UNION` | INT | Union status |
| `PERMTEMP` | INT | Permanent/temporary status |
| `ESTSIZE` | INT | Establishment size |
| `FIRMSIZE` | INT | Firm size |
| `DURUNEMP` | INT | Duration of unemployment |
| `FLOWUNEM` | INT | Flow into unemployment |
| `SCHOOLN` | INT | Student status |
| `EFAMTYPE` | INT | Economic family type |
| `FINALWT` | FLOAT | Survey final weight |
| `last_updated` | TIMESTAMP | Last update time |

## Code Mappings

### CMA (Census Metropolitan Area) Codes

| Code | City |
|------|------|
| 535 | Toronto |
| 537 | Hamilton |

### Immigration Status (immig)

| Code | Status |
|------|--------|
| 1 | Immigrant, landed 10 or less years earlier |
| 2 | Immigrant, landed more than 10 years earlier |
| 3 | Non-immigrant |

### Occupation Codes (NOC_43)

The 43 occupation groups of Statistics Canada's labour force variant of NOC 2021 ([The 2023 Revisions of the Labour Force Survey](https://www150.statcan.gc.ca/n1/pub/71f0031x/71f0031x2023001-eng.htm), Table A-1). The backend's `HousingServiceImpl` has the full list of names. Some examples:

| Code | Occupation |
|------|------------|
| 1 | Legislative and senior management occupations |
| 5 | Professional occupations in finance |
| 12 | Professional occupations in engineering |
| 14 | Health treating and consultation services professionals |
| 20 | Professional occupations in education services |
| 36 | General trades |
| 43 | Labourers in processing, manufacturing and utilities |

### Family Type Codes (EFAMTYPE)

18 economic family types. The backend's `HousingServiceImpl` has the full list of names. Some examples:

| Code | Type |
|------|------|
| 1 | Person not in an economic family |
| 2 | Dual-earner couple, no children or none under 25 |
| 3 | Dual-earner couple, youngest child 0 to 17 |
| 4 | Dual-earner couple, youngest child 18 to 24 |
| 14 | Lone-parent family, parent employed, youngest child 0 to 17 |

## Indexes

### housing_starts_completions

- `idx_city`: lookups by city
- `idx_year_month`: time-series queries
- `UNIQUE (year, month, city)`: prevents duplicate entries

### housing_under_construction

- `UNIQUE (year, month, city)`: prevents duplicate entries

### apartment_starts / apartment_completions

- `UNIQUE (year, month, city)`: prevents duplicate entries

### labour_market

- `idx_cma`: lookups by Census Metropolitan Area
- `idx_year_month (survyear, survmnth)`: time-series queries
