
### Source config

- Sage API URL 
- Sage API token

#### Example:

```
> agent source create
Choose source (mongo, kafka, influx, sage): sage
Enter unique name for this source config: sage_source
Sage API URL: https://ui.sage/mage/api/search
Sage API token: verylongtokenhere
Source config created
```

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


### Pipeline config

- *Pipeline ID* - unique pipeline identifier (use a human-readable name so you could easily use it further)
- *Query file path* - path to a file with sage query. It's recommended to put it to `/usr/src/app/data/sage_queries/` directory
_ *Delay, minutes* - default 0, how many time to wait until data is ready
_ *Interval, minutes* - how often to make a query
- *Number of days to backfill* - default 0
- *Count records?* - to include the number of records as separate metric, default `No`
- *Measurement name* - `what` property for counting records
- (Advanced) *Is 'what' property static?* - if yes, then what property is constant (Measurement name), if no - get value for what property from data
- (Advanced) *Values array path* - Values array path - skip it
- *Value columns with target types* - key-value pairs separated with spaces, format `column_name:target_type column2_name:target_type`. A target type represents how samples of the same metric are aggregated in Anodot. Valid values are: `gauge` (average aggregation), `counter` (sum aggregation), `running_counter`. If `what` property is not static - specified target type will be used for all metrics, or specify a property name where target type is stored
- *Measurement properties names* - key-value pairs separated with spaces, format `column_name:what column2_name:whar2`. If `what` property is not static - instead of an actual `what` value specify a property name where it is stored.
- *Dimensions* - Dimension names delimited with spaces.
- (Advanced) *Additional properties* - additional properties with static values to pass to Anodot as dimensions.  Format - `key1:value1 key2:value2 key3:value3`
- (Advanced) *Tags* - tags.  Format - `key1:value1 key2:value2 key3:value3`

#### Example:

```
> agent pipeline create
Choose source config (sage_source) [sage_source]: 
Pipeline ID (must be unique): sage_pipeline
Count records? [y/N]: y
Measurement name: transactions_count
Value columns with target types. Example - property:counter property2:gauge []: amount:gauge duration:gauge
Measurement names. Example -  property:what property2:what2 []: amount:transaction_amount duration:transaction_duration
Dimensions [[]]: type status
Created pipeline test
>
> agent pipeline create -a
Choose source config (sage_source) [sage_source]: 
Pipeline ID (must be unique): sage_pipeline
Count records? [y/N]: y
Measurement name: transactions_count
Is `what` property static?: y
Values array path []: 
Value columns with target types. Example - property:counter property2:gauge []: value:counter
Measurement names. Example -  property:what property2:what2 []: value:name 
Dimensions [[]]: dim1 dim2
Additional properties []: key1:value1 key2:value2 key3:value3
Tags []: key1:value1 key2:value2 key3:value3
Created pipeline test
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
`properties`| no | Object | Additional properties with static values to pass to Anodot as dimensions. Object with key-value pairs 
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