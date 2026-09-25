# API Reference

Base URL: `http://localhost:8080/api/housing`

## Endpoints

### Housing Data

#### GET `/starts-completions/total`

Returns housing starts and completions by city.

**Response:**
```json
[
  {
    "city": "Toronto",
    "year": 2024,
    "month": 6,
    "totalStarts": 4743,
    "totalCompletions": 3810
  }
]
```

---

#### GET `/starts-completions/ratio`

Returns completion-to-start ratios.

**Response:**
```json
[
  {
    "city": "Toronto",
    "year": 2024,
    "month": 6,
    "ratio": 0.8034
  }
]
```

---

### Labour Market Data

#### GET `/labour-market/occupation`

Returns the occupation of each survey record. The dashboard counts them for each city.

In the labour market endpoints, `city` is `Toronto`, `Hamilton`, or `Unknown` for a record from another area.

**Response:**
```json
[
  {
    "city": "Toronto",
    "occupation": "Professional occupations in finance"
  }
]
```

---

#### GET `/labour-market/family-type`

Returns the family type of each survey record.

**Response:**
```json
[
  {
    "city": "Toronto",
    "familyType": "Dual-earner couple, no children or none under 25"
  }
]
```

---

#### GET `/labour-market/immigration-data`

Returns the immigrant status of each survey record, with its month.

**Response:**
```json
[
  {
    "city": "Toronto",
    "year": 2023,
    "month": 6,
    "immigrantStatus": "Immigrant"
  }
]
```

---

## Error Responses

Errors use the same shape for every status. An unknown path returns `404`, an unsupported method returns `405`, and an unexpected failure returns `500`:

```json
{
  "timestamp": "2024-01-30T12:00:00",
  "status": 404,
  "error": "Not Found",
  "message": "No static resource api/housing/unknown."
}
```

```json
{
  "timestamp": "2024-01-30T12:00:00",
  "status": 500,
  "error": "Internal Server Error",
  "message": "An unexpected error occurred"
}
```

## Interactive Docs

When running locally, Swagger UI is available at `http://localhost:8080/api/docs.html`, and through the frontend at `http://localhost:3000/api/docs.html`.
