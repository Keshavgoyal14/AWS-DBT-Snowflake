# Travel Analytics

dbt project for an Airbnb-style analytics warehouse on Snowflake.

The project follows a simple medallion pattern:

- bronze: raw staging models
- silver: cleaned and standardized models
- gold: reporting marts for analytics and BI tools

Power BI should connect to the gold layer, not the bronze or silver layers.

## Project layout

- [models/bronze](models/bronze) - raw-to-clean staging models
- [models/silver](models/silver) - transformed analytics-ready models
- [models/gold](models/gold) - final reporting tables and exposure metadata
- [models/sources/source.yml](models/sources/source.yml) - Snowflake source definitions
- [macros](macros) - reusable SQL and Jinja helpers
- [snapshots](snapshots) - history tracking for selected dimensions
- [analyses](analyses) - ad hoc analysis queries
- [tests](tests) - custom tests

## Data flow

1. Source data is read from the AIRBNB database, staging schema.
2. Bronze models clean and stage the raw source tables.
3. Silver models standardize and enrich the intermediate data.
4. Gold models produce reporting-ready marts.
5. Power BI reads from AIRBNB.GOLD, primarily [models/gold/fact.sql](models/gold/fact.sql) and optionally [models/gold/obt.sql](models/gold/obt.sql).

## Prerequisites

- Python 3.10+ recommended
- dbt-core 1.11.2
- dbt-snowflake 1.11.0
- Access to a Snowflake account with the AIRBNB database

## Setup

1. Create and activate a virtual environment.
2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Configure your dbt profile for Snowflake in the standard dbt profiles location.

## Run dbt

From the [travel_analytics](.) project directory:

```bash
dbt debug
dbt parse
dbt run
dbt test
dbt build
```

Recommended command order:

1. `dbt debug` to verify credentials and connection
2. `dbt parse` to validate the project config
3. `dbt build` to run models and tests together

## Reporting layer

The gold layer is the reporting boundary for downstream tools.

- Primary reporting table: `AIRBNB.GOLD.FACT`
- Drill-through table: `AIRBNB.GOLD.OBT`
- Power BI exposure: `power_bi_airbnb_dashboard`

Use the Snowflake connector in Power BI Desktop and point it at the AIRBNB.GOLD schema.

## Extending the project

- Add new source tables in [models/sources/source.yml](models/sources/source.yml)
- Add raw cleaning logic in [models/bronze](models/bronze)
- Add business-ready transformations in [models/silver](models/silver)
- Add final marts in [models/gold](models/gold)
- Add reusable SQL logic in [macros](macros)
- Add tests and documentation alongside the models they describe

## Current gold models

- [models/gold/fact.sql](models/gold/fact.sql) - booking-level reporting mart
- [models/gold/obt.sql](models/gold/obt.sql) - wide gold table for detailed analysis
- [models/gold/schema.yml](models/gold/schema.yml) - model documentation, tests, and exposure metadata

## Notes

- Bronze and silver are internal preparation layers.
- Snapshots are for history tracking and should not be the default BI source.
- The repository already includes a root [\.gitignore](../.gitignore) for dbt and Python artifacts.
