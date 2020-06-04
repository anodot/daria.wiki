Supported versions: MySQL 5.7+, MySQL 8.0+, PostgreSQL 9.4+

### System requirements
4 CPU and 2.5 Gb RAM for 2000 records per second.

### Data requirements
* To query data from MySQL or PostgreSQL table it must have a unique auto-incremented ID column. Within a single metric, data should be both sorted by **ID** and **timestamp** in ASC way. ID column will be used as an offset to do pagination.
* **timestamp** column should have timezone information or be stored in the UTC timezone. 

To collect data, the agent periodically executes this query: `SELECT * FROM {table_name} WHERE {offset_column} > {offset} AND ({condition}) LIMIT {limit}`.

### Source CLI config

* *Connection string* - format: `mysql://user@host:port/database`, `postgresql://user@host:port/database`
* *Username*
* *Password*

#### Example:

```
> agent source create
Choose source (influx, kafka, mongo, mysql): mysql
Enter unique name for this source config: mysql_source
Connection string: mysql://root@mysql:3306/test
Username []: 
Password []:
Source config created
```

### Source file config

Property | Type | Description
---------|------|------------
`type` | String | Specify source type. Value - `mysql`
`name` | String | Unique source name - also the config file name
`config` | Object | Source configuration

All properties are required

#### `config` object properties:
Property | Type | Description
---------|------|------------
`connection_string` | String | Format: `mysql://user@host:port/database`
`hikariConfigBean.useCredentials` | Bool | If true - use username and password for authentication (default false)
`hikariConfigBean.username` | String | Username
`hikariConfigBean.password` | String | Password

`connection_string` is required


#### Example
```json
{
  "name": "mysql_source",
  "type": "mysql",
  "config": {
    "connection_string": "mysql://root@mysql:3306/test",
    "hikariConfigBean.username": "",
    "hikariConfigBean.password": "",
    "hikariConfigBean.useCredentials": false
  }
}
```

### Pipeline CLI config

* *Pipeline ID* - unique pipeline identifier (use a human-readable name so you could easily use it further)
* *Table* - Table name. Also, this is added as dimension `table_name` to result
* *Count records?* - to include the number of records as separate metric, default `No`
* *Value columns with target types* - key-value pairs separated with spaces, format `column_name:target_type column2_name:target_type`. Target type represents how samples of the same metric are aggregated in Anodot. Valid values are: `gauge` (average aggregation), `counter` (sum aggregation)
- *Timestamp column name*
- *Timestamp column type* - default :code:`unix`
    - `datetime` (if column has database specific datetime type like `DATETIME` in mysql)
    - `unix_ms` (unix timestamp in milliseconds)
    - `unix` (unix timestamp in seconds)
* *Dimensions* - Names of columns delimited with spaces.
* *Query interval*  - Amount of time to wait before executing the next query
* (Advanced) *Additional properties* - additional properties with static values to pass to Anodot as dimensions.  Format - key1:value1 key2:value2 key3:value3
* (Advanced) *Tags*. Format - key1:value1 key2:value2 key3:value3
* *Limit* - records limit
* *Unique ID column (must be auto-incremented)* - Column by agent does pagination (default - `id`)
* *Collect since (days ago)* - When to pull data from (amount of days ago) - default from 3 days ago
* (Advanced) *Condition* - Filtering condition

Pipeline forms a query `SELECT * FROM {table_name} WHERE {timestamp_name or offset column} > {offset} AND ({condition}) LIMIT {limit}`.

#### Example:

```
> agent pipeline create
Choose source config (test_mysql) [test_mysql]: 
Pipeline ID (must be unique): test
Table name: test
Count records? [y/N]: n
Value columns with target types. Example - column:counter column2:gauge []: Clicks:gauge Impressions:gauge
Timestamp column name: timestamp_unix
Timestamp column type (datetime, unix, unix_ms) [unix]: 
Dimensions [[]]: AdType Country
Query interval (in seconds) [10]:
Limit [1000]: 
Unique ID column (must be auto-incremented) [id]: 
Collect since (days ago) [3]: 
Created pipeline test
>
> agent pipeline create -a
Choose source config (test_mysql) [test_mysql]: 
Pipeline ID (must be unique): test_a
Table name: test
Count records? [y/N]: y
Value columns with target types. Example - column:counter column2:gauge []: Clicks:gauge Impressions:gauge
Timestamp column name: timestamp_unix
Timestamp column type (datetime, unix, unix_ms) [unix]: 
Dimensions [[]]: AdType Country
Query interval (in seconds) [10]:
Additional properties []: key1:val1 key2:val2
Tags []: key1:val1 key2:val2
Limit [1000]: 
Unique ID column (must be auto-incremented) [id]: 
Collect since (days ago) [3]: 
Condition: Country="USA"
```

### Pipeline File config

#### Properties list
Property | Required | Property name in config file | Value type in config file | Description
---------|----------|------------------------------|---------------------------|------------
*Source* | yes | source | String | Source config name
*Pipeline ID* | yes | `pipeline_id` | String | Unique pipeline identifier (use human-readable name so you could easily use it further)
*Table name* | yes | `table` | String | 
*Values* | yes | `values` | object | Key-value pairs. A target type represents how samples of the same metric are aggregated in Anodot. Valid values are: `gauge` (average aggregation), `counter` (sum aggregation). If `what` property is not static - instead of an actual target type specify a property name where the target type is stored
*Count records?* | no | `count_records` | Bool | to include amount of records as separate metric, default `false`
*Dimensions* | yes | `dimensions` | List of strings | Names of columns which will be used as dimensions, columns may be only string. These fields may be missing in a record
*Query interval* | no | `queryInterval` | Int | Amount of time to wait before executing the next query,
*Timestamp* | yes | `timestamp` | Object | Names of columns which will be used as dimensions, columns may be only string
*Additional properties* | no | `properties` | Object with key-value pairs | Additional properties with static values to pass to Anodot as dimensions.
*Tags* | no | `tags` | Object with key-value pairs | Tags
*Collect since (days ago)* | no | `initial_offset` | Integer | When to pull data from (amount of days ago) - default 3 days ago
*Unique ID column (must be auto-incremented)* | yes | `offset_column` | String | Column by witch agent does pagination
*Limit* | no | `limit` | Integer | Records limit in a query
*Condition* | no | `condition` | String | Filtering condition

When editing pipelines only `pipeline_id` is required.

#### `Timestamp` object properties:
Property | Type | Description
---------|------|------------
`type` | String | `string`, `unix` or `unix_ms`
`name` | String | Property name

All properties are required


#### Examples

**Simple**:
```json
[
  {
    "source": "test_mysql",
    "pipeline_id": "test_mysql_file_short",
    "table": "test",
    "values": {"Clicks": "gauge","Impressions": "gauge"},
    "target_types": ["gauge", "gauge"],
    "dimensions": ["AdSize", "Country"],
    "timestamp": {
      "type": "unix_ms",
      "name": "timestamp_unix_ms"
    },
    "initial_offset": "3"
  },
  {
    "source": "test_mysql",
    "pipeline_id": "test_mysql_file_full",
    "table": "test",
    "values": {"Clicks": "gauge","Impressions": "gauge"},
    "target_types": ["gauge", "gauge"],
    "count_records": true,
    "dimensions": ["AdSize", "Country"],
    "timestamp": {
      "type": "datetime",
      "name": "timestamp_datetime"
    },
    "properties": {"key1": "val1", "key2":  "val2"},
    "tags": {"key1": "val1", "key2":  "val2"},
    "offset_column": "id",
    "initial_offset": "0",
    "limit": 500,
    "condition": "Country = \"USA\""
  }
]
```