# Introduction to SQL (Codefinity)

My solutions from Codefinity's Introduction to SQL course. The queries run against a sample `country` table (name, continent, region, capital, population, surface area).

## What's here

- **advanced_data_filtering/**: `WHERE` with `AND`, `OR` and `NOT`, plus sorting with `ORDER BY`
- **aggregate_functions/**: `COUNT`, `SUM`, `AVG`, `MIN` and `MAX`, plus challenges that combine them

Each folder holds one exercise in its own `query.sql`.

## Example

```sql
SELECT name, region, capital, population
FROM country
WHERE continent = 'Europe' AND population > 1000000
ORDER BY region ASC, capital ASC;
```

## Why it matters for security

Filtering and counting records is the same skill an analyst uses to search logs in a SIEM: narrow down to the events that matter, then count and sort them.
