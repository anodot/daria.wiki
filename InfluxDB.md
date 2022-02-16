Supported versions: InfluxDB 1.0+

Influx integration requires write access to store state of pipelines (last processed timestamp). It can be stored in the same DB as source data or in a separate database installed, for example alongside the agent.

Data is written to measurement name `agent_timestamps` with tag `pipeline_id` and a field `last_timestamp`. Example: `agent_timestamps,pipeline_id=<pipeline_id> last_timestamp=<timestamp>`

### Source CLI config

* *InfluxDB API url* - ex. `http://influx:8086` or `https://influx:8086`
* *Username*
* *Password*
* *Database*
* *Write InfluxDB API url* - ex. `http://influx:8086` or `https://influx:8086`. The agent needs to store its state in influx so if you have read-only access to your data, here you can specify a different DB for writing
* *Username*
* *Password*
* *Write Database*
* *Initial offset* - string, specify the date in the format "dd/MM/yyyy HH:mm" from which to pull data from or amount of days (integer) ago. By default, data is pulled from the current timestamp.

#### Example:

```
> agent source create
Choose source (mongo, kafka, influx): influx
Enter a unique name for this source config: influx_source
InfluxDB API url: http://influx:8086
Username: user
Password: password
Database: test
Initial offset []: 19/03/2019 12:53
Source config created
```

```
> agent source create
Choose source (mongo, kafka, influx): influx
Enter a unique name for this source config: influx_source
InfluxDB API url: http://influx:8086
Username: user_ro
Password: password
Database: test
Write InfluxDB API url: http://influx_for_writing:8086
Username: user
Password: password
Write Database: test
Initial offset []: 90
Source config created
```

### Source file config

Property | Type | Description
---------|------|------------
`type` | String | Specify source type. Value - `influx`
`name` | String | Unique source name - also the config filename
`config` | Object | Source configuration

All properties are required

#### `config` object properties:
Property | Type | Required | Description
---------|------|----------|-------------
`host` | String | yes | URL to influx API, e.g. "http://influx:8086"
`db` | String | yes | Influx database name
`username` | String | no | Influx username
`password` | String | no | Password 
`write_host` | String | no | URL to influx API, e.g. "http://influx:8086" for writing agent state. If not specified it writes to a previous one
`write_db` | String | no | Influx database name
`write_username` | String | no | Influx username
`write_password` | String | no | Password 
`offset` | String | no | Specify the date in the format "dd/MM/yyyy HH:mm" from which to pull data from or amount of days (integer) ago. If the string is empty, data is pulled from the beginning.

All properties are required

#### Example
```json
{
  "type": "influx",
  "name": "influx_source",
  "config": {
    "host": "http://influx:8086",
    "db": "test",
    "username": "user",
    "password": "password",
    "write_host": "http://influx_to_write:8086",
    "write_db": "test",
    "write_username": "user",
    "write_password": "password",
    "offset": 90
  }
}
```

### Pipeline CLI config

* *Pipeline ID* - unique pipeline identifier (use a human-readable name so you could easily use it further)
* *Measurement name* - metric name in InfluxDB from which to make a query. Also, this is added as dimension `measurement_category` to result
* *Query* - custom query to InfluxDB. Column name from which SELECT query performed should be added into Dimensions/Values configuration fields. Please always add {TIMESTAMP_CONDITION} constant to the where clause (see **Advanced with Query** example)
* *Value* - enter column names, separated with spaces or `*` to select all fields
* *Target type* - represents how samples of the same metric are aggregated in Anodot. Valid values are: `gauge` (average aggregation), `counter` (sum aggregation)
* Dimensions. (**NOTE: Values for dimensions should be stored as [tags](https://docs.influxdata.com/influxdb/v1.7/concepts/glossary/#tag) in Influx DB.**)
    * Basic
        * *Dimensions* - Names of columns delimited with spaces. These fields may be missing in a record
    * Advanced
        * *Required dimensions* - Names of columns delimited with spaces. If these fields are missing in a record, it goes to error stage
        * *Optional dimensions* - Names of columns delimited with spaces. These fields may be missing in a record
* (Advanced) *Static dimensions* - dimensions with static values to pass to Anodot.  Format - key1:value1 key2:value2 key3:value3
* (Advanced) *Tags* - tags. Format - key1:value1 key2:value2 key3:value3
* *Delay* - how much time to wait until data has arrived, default 0. Format: Number + unit, example: 10s, 15m, 1h
* *Interval* - How often to make a query, integer, seconds. Default - 60 seconds
* (Advanced) *Filtering condition* - condition to add to the where clause (use InfluxDB query syntax)

Pipeline forms a query `SELECT {dimensions},{values} FROM {measurement} WHERE (time >= {last_timestamp} AND time < {last_timestamp}+{interval} and time < now()-{delay}) AND ({filtering_condition})` and runs it every n seconds defined in the interval config. Last processed timestamp is saved back to influxdb (measurement `agent_timestamps`, same db used in the pipeline)

Illegal characters `.`, `<` and space are replaced with underscores `_`

#### Example:

```
> agent pipeline create
Choose source config (influx_source) [influx_source]:
Choose destination (http) [http]:
Pipeline ID (must be unique): influx_cpu
Measurement name: cpu
Value columns names: usage_active usage_idle
Target type (counter, gauge) [gauge]:
Dimensions: cpu host zone
Delay [0s]: 
Interval, seconds [60]: 
Created pipeline influx_cpu
>
> agent pipeline create -a
Choose source config (influx_source) [influx_source]:
Choose destination (http) [http]:
Pipeline ID (must be unique): influx_cpu
Measurement name: cpu
Value: *
Target type (counter, gauge) [gauge]:
Required dimensions: cpu host
Optional dimensions: zone
Static dimensions []: key1:value1 key2:value2 key3:value3
Tags []: key1:value1 key2:value2 key3:value3
Delay [0s]: 3m
Interval, seconds [60]: 
Filtering condition []: host = 'msk-air-trn1'
Created pipeline influx_cpu
```

### Pipeline File config

#### Properties list
Property | Required | Property name in config file | Value type in config file | Description
---------|----------|------------------------------|---------------------------|------------
*Source* | yes | source | String | Source config name
*Pipeline ID* | yes | `pipeline_id` | String | Unique pipeline identifier (use a human-readable name so you could easily use it further)
*Measurement name* | yes | `measurement_name` | String | metric name in InfluxDB from which to make a query. Also, this is added as dimension `measurement_category` to result. Required if `query` is not provided.
*Query* | yes | `query` | String | Query. Required if `measurement_name` is not provided. Please always add {TIMESTAMP_CONDITION} constant to the where clause so the agent can make queries based on the timestamp
*Value* | yes | `value` | List of strings | Value column names, columns may be only numeric. If you want to select all fields, use `["*"]`
*Target type* | no | `target_type` | String | represents how samples of the same metric are aggregated in Anodot. Valid values are: `gauge` (average aggregation), `counter` (sum aggregation)
*Dimensions* | yes | `dimensions` | List of strings | Names of columns that will be used as dimensions, columns may only be strings. These fields may be missing in a record
*Static dimensions* | no | `properties` | Object with key-value pairs | Dimensions with static values to pass to Anodot as dimensions.
*Tags* | no | `tags` | Object with key-value pairs | Tags
*Delay* | no | `delay` | String | how much time to wait until data has arrived, default 0. Format: Number + unit, example: 10s, 15m, 1h
*Interval* | no | `interval` | Integer | How often to make a query, integer, seconds. Default - 60 seconds
*Filtering condition* | no | `filtering` | String | condition to add to the where clause (use InfluxDB query syntax)
*Transformation* | no | `transform ` | String | See [transformations](https://github.com/anodot/daria/wiki/Transformations) page


**Advanced configs**

- *Dimensions* - You can specify required and optional dimensions. If a required column is missing in the record, it goes to the error stage. If an optional dimension is missing - the record goes to further processing
```json
{
  "dimensions": {
    "required": ["cpu", "host"],
    "optional": ["zone"]
  }
}
```

#### Examples

**Simple**:
```json
{
  "source": "test_influx",
  "pipeline_id": "test_influx_file_short",
  "measurement_name": "cpu_test",
  "value": {"usage_active": "gauge", "usage_idle": "gauge"},
  "dimensions": ["cpu", "host", "zone"]
}
```

**Advanced**:
```json
[
  {
    "source": "test_influx",
    "pipeline_id": "test_influx_file_full",
    "measurement_name": "cpu_test",
    "value": {"usage_active": "gauge", "usage_idle": "gauge"},
    "dimensions": {
      "required": ["cpu", "host"],
      "optional": ["zone"]
    },
    "target_type": "gauge",
    "properties": {"key1": "value1", "key2": "value2", "key3": "value3"},
    "tags": {"key1": ["value1"], "key2": ["value2"], "key3": ["value3"]},
    "delay": "10m",
    "interval": "300",
    "filtering": "zone == 'GF'"
  }
]
```

**Advanced with Query**:
```json
[
  {
    "source": "test_influx",
    "pipeline_id": "test_influx_file_full",
    "query": "SELECT cpu_value,hdd_value,hostaname FROM cpu_test,hdd_test WHERE {TIMESTAMP_CONDITION} AND 1=1",
    "value": {"cpu_value": "counter", "hdd_value": "counter"},
    "dimensions": {
      "required": [],
      "optional": ["zone", "hostname"]
    },
    "target_type": "gauge",
    "properties": {"key1": "value1", "key2": "value2", "key3": "value3"},
    "tags": {"key1": ["value1"], "key2": ["value2"], "key3": ["value3"]},
    "delay": "10m",
    "interval": "300",
    "filtering": "zone == 'GF'"
  }
]
```

