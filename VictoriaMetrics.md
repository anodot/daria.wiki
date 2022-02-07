* [Source file config](#source-file-config)
* [Pipeline file config](#pipeline-file-config)
* [Data transformation](#data-transformation)

### Source file config

Property | Type | Description
---------|------|------------
`type` | String | Specify source type. Value - `victoria`
`name` | String | Unique source name - also the config file name
`config` | Object | Source configuration

All properties are required

#### `config` object properties:
Property | Type | Required | Description
---------|------|----------| -----------
url      |String| yes     | VictoriaMetrics URL, e.g. `http://victoriametrics:8428`
username | String | no     | username
password | String | no     | password
verify_ssl | Boolean | no  | whether to verify SSL certificate when connecting via HTTPS, default: `true`
query_timeout | Integer | no | VictoriaMetrics query timeout in seconds, 15 by default

**Example**
```json
[
  {
  "name": "test_ victoria",
  "type": "victoria",
  "config": {
    "url": "http://victoriametrics:8428",
    "username": "",
    "password": ""
  }
}
]
```

### Pipeline File config

#### Properties list
Property | Required | Property name in config file | Value type in config file | Description
---------|----------|------------------------------|---------------------------|------------
*Source* | yes      | `source`                     | String                    | Source config name
*Pipeline ID* | yes | `pipeline_id`                | String                    | Unique pipeline identifier (use human-readable name so you could easily use it further)
*Query*  | yes      | `query`                      | String                    | Query to export data from VictoriaMetrics, query may contain any [PromQL selector](https://prometheus.io/docs/prometheus/latest/querying/basics/#querying-prometheus)
*Aggregated metric name* | no | `aggregated_metric_name` | String              | The name that will be applied to query results that aggregate multiple metrics (for example increase() or rate() functions)
*Collect since*     | yes | `days_to_backfill`     | Integer                   | Collect data starting N days ago
*Query interval*    | yes | `interval`             | Integer                   | Query data every N seconds
*Delay*             | no  | `delay`                | Integer                   | Collect data with a specified delay, e.g. the pipeline will retrieve data until `now -(minus) delay`, it will not fetch the latest data immediately
*Static dimensions* | no | `properties`        | Object with key-value pairs | Dimensions with static values to pass to Anodot.
*Tags*              | no  |`tags`                  | Object with key-value pairs | Tags
#### Examples

**Simple**:
```json
[{
  "query": "match[]={__name__!=\"\"}",
  "days_to_backfill": 3,
  "interval": 10,
  "pipeline_id": "victoria_test",
  "source": "victoria_test"
}]
```

**Advanced**:
```json
[{
  "query": "match[]={__name__!=\"\"}",
  "days_to_backfill": 3,
  "interval": 10,
  "pipeline_id": "victoria_test",
  "source": "victoria_test",
  "aggregated_metric_name": "my_metric",
  "delay": 10,
  "properties": { "version": "1.10" },
  "tags": { "env": "prod" }
}]
```