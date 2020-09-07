### Source config

- *VictoriaMetrics API URL* - a URL to access VictoriaMetrics, example `http://victoriametrics:8428`
- *Username*
- *Password*
- *Verify ssl certificate?* - should the ssl certificate be verified when using https
- *Query timeout* - VictoriaMetrics query timeout

#### Example:

```
> agent source create -a
Choose source (influx, kafka, mongo, mysql, postgres, elastic, splunk, directory, sage, victoria): victoria
Enter unique name for this source config: victoria_test
VictoriaMetrics API URL: http://victoriametrics:8428
VictoriaMetrics username []: username
VictoriaMetrics password []: password
Verify ssl certificate? Y/n: 
Query timeout (in seconds) [15]:
Source config created
```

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
url      |String| yes     | VictoriaMetrics URL, e.g. `mongodb://mongo:27017`
username | String | no     | username
password | String | no     | password
verify_ssl | Integer | no  | 0 or 1 representing a boolean, either to verify ssl certificate when connecting via https or not, 1 (true) by default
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
### Pipeline CLI config

Example of a query: {\_\_name__=~"log.*"}[10s] - this query will return all metrics which names start with log and are in the range of 10 seconds before the specified timestamp (the timestamp is passed as a part of a query request sent to VictoriaMetrics)

#### Example:

```
> agent pipeline create
Choose source config (victoria_test) [victoria_test]: 
Pipeline ID (must be unique): victoria_test
Query to export data from VictoriaMetrics: {__name__!=""}
Collect since (days ago) []: 3
Query interval (in seconds): 10
Created pipeline victoria_test
Would you like to see the result data preview? [Y/n]: n
```

```
> agent pipeline create -a
Choose source config (victoria_test):
Pipeline ID (must be unique): victoria_pipeline
Query to export data from VictoriaMetrics: {__name__!=""}
Aggregated metric name: my_metric
Collect since (days ago) [0]: 3
Query interval (in seconds): 100
Delay (in minutes) [0]: 
Additional properties []: key1:value1 key2:value2
Tags []: key1:value1 key2:value2
Created pipeline victoria_pipeline
Would you like to see the result data preview? [Y/n]: n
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
*Additional properties* | no | `properties`        | Object with key-value pairs | Additional properties with static values to pass to Anodot as dimensions.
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