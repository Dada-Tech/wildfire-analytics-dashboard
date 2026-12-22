# Wildfire dbt models

Turns the raw wildfire tables in BigQuery into the tables behind the dashboard.

| Model | What it does |
| :-- | :-- |
| `stg_staging__active`, `stg_staging__historic` | Clean up names, types and coordinates from the raw tables |
| `wf_active_remove_outliers` | Drops active fires with a missing or future start date |
| `dim_wildfire_active_stage_of_control` | Explains each stage of control |
| `dim_wildfire_historical_number` | Maps fire number codes to forest areas |
| `fact_active_fires` | Active fires joined with their stage of control |
| `fact_historical_fires` | Alberta's historical fires joined with their forest area |

Load the seed tables, then build and test the models:

```bash
dbt deps
dbt seed
dbt build
```

By default, the historical staging model reads every row. For a quick test run, limit it to 50 rows:

```bash
dbt build --vars '{is_test_run: true}'
```
