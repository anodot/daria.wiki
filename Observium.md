### Source file config

Property | Type
---------|-----
`type` | String
`name` | String
`config` | Object

All properties are required

#### `config` object properties:
Property | Type | Required | Description
---------|------|----------|------------
`url`      |String| yes | Observium URL
`endpoint` | String | yes | From which endpoint to collect data. Available options are: `ports`, `mempools`, `processors`, `storage`
`username` | String | yes | API username
`password` | String | yes | API password
`verify_ssl` | Boolean | no | Whether to verify SSL certificates on HTTP queries
`query_timeout` | Integer | no | HTTP query timeout

**Example**
```json
[
  {
    "type": "observium",
    "name": "observium_ports",
    "config": {
      "url": "http://some-server:8080",
      "username": "admin",
      "password": "admin",
      "endpoint": "ports"
    }
  }
]
```

### Pipeline File config

#### Properties list
Property | Required | Value type in config file | Description
---------|----------|---------------------------|------------
`source`      | yes | String   | Source config name
`pipeline_id` | yes | String   | Unique pipeline identifier
`interval`    | yes | Integer  | Query data every N seconds
`count_records` | no | Boolean | Whether to include the number of records as a separate metric, default `false`
`dimensions`  | no | Object | Which fields to use as dimensions. If not specified, default dimensions will be used, see the list below 
`values`      | no | Object | Value columns with target types. If not specified, default values will be used, see the list below
`params`      | no | Object | Key-value pairs to pass as query parameters when querying data in order to filter results on the Observium side. See the list of allowed parameters below
`rename_dimensions_mapping` | no | Key-value pairs that represent dimensions to be renamed and their new corresponding names
`tags` | no | Tags that will be added to all metrics
`properties` | no | Dimensions with static values that will be added to all metrics

#### `dimensions` object properties:
Property | Type | Description
---------|------|------------
`required` | List of strings | These properties are always present in a record
`optional` | List of strings | These properties may be missing in a record

#### Examples

**Simple**:
```json
[{
  "source": "solarwinds_file",
  "pipeline_id": "solarwinds_file",
  "query": "SELECT TOP 1000 NodeID, DateTime, Archive, MinLoad, MaxLoad, AvgLoad, TotalMemory, MinMemoryUsed, MaxMemoryUsed, AvgMemoryUsed, AvgPercentMemoryUsed FROM Orion.CPULoad WHERE {TIMESTAMP_CONDITION}",
  "delay": 0,
  "days_to_backfill": 0,
  "interval": 60,
  "timestamp": {
    "name": "DateTime",
    "type": "string",
    "format": "yyyy-MM-dd'T'HH:mm:ss"
  },
  "count_records": false,
  "values": {
    "MinMemoryUsed": "gauge",
    "AvgPercentMemoryUsed": "gauge"
  },
  "measurement_names": {
    "MinMemoryUsed": "MinMemoryUsed",
    "AvgPercentMemoryUsed": "AvgPercentMemoryUsed"
  },
  "dimensions": {
    "required": ["NodeID"],
    "optional": []
  }
}]
```