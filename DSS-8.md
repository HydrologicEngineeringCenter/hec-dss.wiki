### Tables

All in schema `dss'

#### `catalog`
| Column    | Type   | Description |
|-----------|--------|-------------|
| id        | INTEGER | Unique identifier for the data-set|
| record_type | integer| following DSS 7 conventions 100=Regular Time Series, |
| dss_path  | TEXT   | A 'key' to data with six parts delimited by '/' (e.g., "/A/B/C/D/E/F/") DSS convention |
| meta_data | JSON   | Metadata including x, y, z coordinates, units, and data type |
| data_source|TEXT   | table name or pointer to external data|


