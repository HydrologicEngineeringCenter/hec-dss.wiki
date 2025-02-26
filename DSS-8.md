### Tables

All under schema `dss'

#### `catalog`
| Column    | Type   | Description |
|-----------|--------|-------------|
| id        | INTEGER | Unique identifier for the data-set|
| dss_path  | TEXT   | A 'key/uri' to data with six parts delimited by '/' (e.g., "time-series:/A/B/C/D/E/F/") |
| meta_data | JSON   | Metadata including x, y, z coordinates, units, and data type |
| data_source|TEXT   | table name or URI to external data|
| deleted  | boolean | has this data-set been deleted?|


note:,  may need to pull out the json, and introduce locations.

### `alias` 

| Column    | Type   | Description |
|-----------|--------|-------------|
| catalog_id| INTEGER| FK to catalog|
| alias     | TEXT   | alternate 'key'  |






#### `time_series_id`    (table named with id suffix)
| Column     | Type    | Description |
|------------|---------|-------------|
| time       | TIMESTAMP | Time of observation (primary key) |
| value      | REAL    | Data value |
| Flags      | int    | Flags |

#### `paired_data_id`  
| Column     | Type    | Description |
|------------|---------|-------------|
| row_id        | INTEGER | primary key |
| x_value    | REAL    | Independent variable (e.g., flow) |
| y_value    | REAL    | Dependent variable (e.g., stage) |

#### `text_table_id`  
| Column     | Type    | Description |
|------------|---------|-------------|
| text| JSON    | text table |


