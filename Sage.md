
### Source file config

Property | Type | Description
---------|------|------------
`type` | String | Specify source type. Value - `kafka`
`name` | String | Unique source name - also the config file name
`config` | Object | Source configuration

All properties are required

#### `config` object properties:
Property | Type | Required | Description
---------|------|----------| -----------
`url` | String | Yes | Sage API URL
`token` | String | Yes | Sage API token

All properties are required


#### Example
```json
[
  {
    "type": "sage",
    "name": "sage_source",
    "config": {
      "url": "https://ui.sage/mage/api/search",
      "token": "verylongtokenhere"
    }
  }
]
```

### Pipeline File config

#### Properties list
Property | Required |  Value type | Description
---------|----------|----------------------------|------------
`source` | yes | String | Source config name
`pipeline_id`| yes | String | Unique pipeline identifier (use human-readable name so you could easily use it further)
`interval` | yes | Integer | How often to make a query
`delay` | no | Integer | default 0, how many time to wait until data is ready
`days_to_backfill` | no | Integer | default 0, days t backfill
`static_what` | no | bool | If measurement_name is static. Default `true`
`count_records` | no | bool | to include the number of records as separate metric, default false
`count_records_measurement_name` | no | String | `what` property for counting records
`values` | yes | Object | Key-value pairs (`target_type`). A target type represents how samples of the same metric are aggregated in Anodot. Valid values are `gauge` (average aggregation), `counter` (sum aggregation), `running_counter`. If what property is not static - instead of an actual target type specify a property name where the target type is stored
`measurement_names` | yes | Object | Key-value pairs (`property:name`). If what property is not static - instead of an actual what value specify a property name where it is stored.
`dimensions` | yes | Array | Dimensions names
`properties`| no | Object | Dimensions with static values to pass to Anodot. Object with key-value pairs 
`tags` | no | Object | Tags. Object with key-value pairs 

When editing pipelines only `pipeline_id` is required.

#### Example

```json
[
  {
    "source": "sage_source",
    "pipeline_id": "sage_pipeline",
    "count_records": true,
    "count_records_measurement_name": "count_events",
    "measurement_names": {"property":  "measurement_name"},
    "values": {"property":  "gauge"},
    "dimensions": ["dim1", "dim2"],
    "query_file": "/usr/src/app/data/sage_queries/query.txt",
    "interval": 5,
    "days_to_backfill": 7,
    "delay": 1
  }
]
```

### Troubleshooting
If you see no data for a pipeline check `sage_http_error` metric.
- 4xx errors mean authentication problems like incorrect sage token.
- 5xx errors mean problems ether with the query or with sage itself being unavailable. To troubleshoot check query in the sage ui

### Recommended alerts to set:
- Non-negative delta for `pipeline_outgoing_records_total` equals 0 or no data.
  This will allow to track if a pipeline stops sending any data 

