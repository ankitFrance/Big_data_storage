## 1. KPIs

### Headline KPIs
*Current year (CY) vs. previous year (PY), each with a YoY % change:*
- Total CY Casualties
- Total CY Accidents
- CY Fatal Casualties
- CY Serious Casualties
- CY Slight Casualties

### Supporting KPIs (CY)
- Casualties by vehicle group (`Car`, `Bike`, `Bus`, `Van`, `Agricultural vehicle`, `Others`)
- Casualties by road type
- Casualties by urban or rural area
- Casualties by light condition (`Day` or `Dark`)
- Casualties by month (CY vs. PY)
- Casualties by location (map)

> **Note:** All KPIs can be filtered by road conditions.

---

## 2. Gold Layer Schema

- **Bronze:** Raw Excel sheet loaded as-is.
- **Silver:** Cleaned and typed data (headers promoted, data types set, and the `"Fetal"` typo replaced with `"Fatal"`).
- **Gold:** Star schema built for the KPIs above, with a grain of **one row per accident**.

```sql
CREATE SCHEMA gold;

CREATE TABLE gold.dim_date (
  date_key INT PRIMARY KEY,
  full_date DATE,
  month INT,
  month_name VARCHAR(10),
  quarter INT,
  year INT,
  day_of_week VARCHAR(10)
);

CREATE TABLE gold.dim_severity (
  severity_key SERIAL PRIMARY KEY,
  severity VARCHAR(10)
);

CREATE TABLE gold.dim_location (
  location_key SERIAL PRIMARY KEY,
  local_authority VARCHAR(100),
  police_force VARCHAR(100),
  urban_or_rural VARCHAR(10)
);

CREATE TABLE gold.dim_road (
  road_key SERIAL PRIMARY KEY,
  road_type VARCHAR(50),
  speed_limit INT,
  junction_control VARCHAR(60),
  junction_detail VARCHAR(60)
);

CREATE TABLE gold.dim_conditions (
  conditions_key SERIAL PRIMARY KEY,
  light_conditions VARCHAR(50),
  light_group VARCHAR(5),
  weather_conditions VARCHAR(50),
  road_surface_conditions VARCHAR(50),
  carriageway_hazards VARCHAR(60)
);

CREATE TABLE gold.dim_vehicle (
  vehicle_key SERIAL PRIMARY KEY,
  vehicle_type VARCHAR(60),
  vehicle_group VARCHAR(30)
);

CREATE TABLE gold.fact_accident (
  accident_key BIGSERIAL PRIMARY KEY,
  accident_index VARCHAR(20) UNIQUE,
  date_key INT REFERENCES gold.dim_date,
  severity_key INT REFERENCES gold.dim_severity,
  location_key INT REFERENCES gold.dim_location,
  road_key INT REFERENCES gold.dim_road,
  conditions_key INT REFERENCES gold.dim_conditions,
  vehicle_key INT REFERENCES gold.dim_vehicle,
  accident_time TIME,
  latitude NUMERIC(9,6),
  longitude NUMERIC(9,6),
  number_of_casualties INT,
  number_of_vehicles INT
);
```

---

## 3. OLAP Queries

### Base Flat View
Creates a unified view so each KPI query only needs to reference a single object:

```sql
CREATE VIEW gold.v_accident AS
SELECT f.*, d.year, d.month, d.month_name, s.severity,
       l.local_authority, l.urban_or_rural, r.road_type,
       c.light_group, c.road_surface_conditions, v.vehicle_group
FROM gold.fact_accident f
JOIN gold.dim_date d       ON f.date_key = d.date_key
JOIN gold.dim_severity s   ON f.severity_key = s.severity_key
JOIN gold.dim_location l   ON f.location_key = l.location_key
JOIN gold.dim_road r       ON f.road_key = r.road_key
JOIN gold.dim_conditions c ON f.conditions_key = c.conditions_key
JOIN gold.dim_vehicle v    ON f.vehicle_key = v.vehicle_key;
```

### Headline KPIs with YoY Change

```sql
WITH y AS (
  SELECT year,
    SUM(number_of_casualties) AS cas,
    COUNT(*) AS acc,
    SUM(number_of_casualties) FILTER (WHERE severity='Fatal')   AS fatal,
    SUM(number_of_casualties) FILTER (WHERE severity='Serious') AS serious,
    SUM(number_of_casualties) FILTER (WHERE severity='Slight')  AS slight
  FROM gold.v_accident
  -- WHERE road_surface_conditions IN (...)
  GROUP BY year
)
SELECT cy.cas, cy.acc, cy.fatal, cy.serious, cy.slight,
  ROUND(100.0*(cy.cas-py.cas)/py.cas,2)             AS cas_yoy,
  ROUND(100.0*(cy.acc-py.acc)/py.acc,2)             AS acc_yoy,
  ROUND(100.0*(cy.fatal-py.fatal)/py.fatal,2)       AS fatal_yoy,
  ROUND(100.0*(cy.serious-py.serious)/py.serious,2) AS serious_yoy,
  ROUND(100.0*(cy.slight-py.slight)/py.slight,2)    AS slight_yoy
FROM y cy 
JOIN y py ON cy.year = (SELECT MAX(year) FROM y)
         AND py.year = (SELECT MAX(year) - 1 FROM y);
```

### CY vs. PY Casualties by Month

```sql
SELECT month, month_name,
  SUM(number_of_casualties) FILTER (WHERE year = (SELECT MAX(year)-1 FROM gold.v_accident)) AS py_casualties,
  SUM(number_of_casualties) FILTER (WHERE year = (SELECT MAX(year)   FROM gold.v_accident)) AS cy_casualties
FROM gold.v_accident
-- WHERE road_surface_conditions IN (...)
GROUP BY month, month_name 
ORDER BY month;
```

### CY Casualties by Vehicle Group

```sql
SELECT vehicle_group, SUM(number_of_casualties) AS casualties
FROM gold.v_accident
WHERE year = (SELECT MAX(year) FROM gold.v_accident)
  -- AND road_surface_conditions IN (...)
GROUP BY vehicle_group 
ORDER BY casualties DESC;
```

### CY Casualties by Road Type

```sql
SELECT road_type, SUM(number_of_casualties) AS casualties
FROM gold.v_accident
WHERE year = (SELECT MAX(year) FROM gold.v_accident)
  -- AND road_surface_conditions IN (...)
GROUP BY road_type 
ORDER BY casualties DESC;
```

### CY Casualties by Urban/Rural and Light Condition

```sql
SELECT 'Urban/Rural' AS dimension, urban_or_rural AS category,
       SUM(number_of_casualties) AS casualties,
       ROUND(100.0*SUM(number_of_casualties)/SUM(SUM(number_of_casualties)) OVER (),1) AS pct
FROM gold.v_accident
WHERE year = (SELECT MAX(year) FROM gold.v_accident)
  -- AND road_surface_conditions IN (...)
GROUP BY urban_or_rural

UNION ALL

SELECT 'Light', light_group, SUM(number_of_casualties),
       ROUND(100.0*SUM(number_of_casualties)/SUM(SUM(number_of_casualties)) OVER (),1)
FROM gold.v_accident
WHERE year = (SELECT MAX(year) FROM gold.v_accident)
  -- AND road_surface_conditions IN (...)
GROUP BY light_group;
```

### Casualties by Location (Map)

```sql
SELECT latitude, longitude, SUM(number_of_casualties) AS casualties
FROM gold.v_accident
WHERE year = (SELECT MAX(year) FROM gold.v_accident)
  -- AND road_surface_conditions IN (...)
GROUP BY latitude, longitude;
```
