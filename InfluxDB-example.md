### Input data

![source data](https://github.com/anodot/daria/blob/master/docs/img/source_data.png)

This is what we have in our InfluxDb instance.

### Pipeline configuration

```
> agent pipeline create
Choose source config (influx_source) [influx_source]:
Choose destination (http) [http]:
Pipeline ID (must be unique): influx_cpu
Measurement name: cpu
Value columns names: usage_active usage_idle
Target type (counter, gauge) [gauge]:
Dimensions: cpu host zone
Created pipeline influx_cpu
```

* `Measurement name: cpu` - here we type our [measurement](https://docs.influxdata.com/influxdb/v1.7/concepts/key_concepts/#measurement) name (like a table) from which we want to select data 
* `Value columns names: usage_active usage_idle` - these are our value [fields](https://docs.influxdata.com/influxdb/v1.7/concepts/key_concepts/#field-set) (we can have type multiple values here), they can only be numeric
* `Dimensions: cpu host zone` - these are [tag fields](https://docs.influxdata.com/influxdb/v1.7/concepts/key_concepts/#tag-set), they can only be of string type

From this input the query to InfluxDB is formed: `SELECT "cpu"::tag,"host"::tag,"zone"::tag,"usage_active"::field,"usage_idle"::field FROM "cpu" WHERE "time" > {last_timestamp} LIMIT {limit}`.
Agent makes this query and transforms data it's received to [Anodot metrics](https://support.anodot.com/hc/en-us/articles/360001268933-Metrics-) 

### Output

```json
[
  {
    "timestamp": 1555319249,
    "properties": {
      "target_type": "gauge",
      "cpu": "cpu-total-usage",
      "host": "msk-air-trn4",
      "zone": "GF",
      "measurement_category": "cpu",
      "what": "usage_active"
    },
    "value": 0.94
  },
  {
    "timestamp": 1555319249,
    "properties": {
      "target_type": "gauge",
      "cpu": "cpu-total-usage",
      "host": "msk-air-trn4",
      "zone": "GF",
      "measurement_category": "cpu",
      "what": "usage_idle"
    },
    "value": 30.77
  },
  {
    "timestamp": 1555319249,
    "properties": {
      "target_type": "gauge",
      "cpu": "cpu-total-usage",
      "host": "msk-air-trn0",
      "zone": "GEO",
      "measurement_category": "cpu",
      "what": "usage_active"
    },
    "value": 0.2
  },
  {
    "timestamp": 1555319249,
    "properties": {
      "target_type": "gauge",
      "cpu": "cpu-total-usage",
      "host": "msk-air-trn0",
      "zone": "GEO",
      "measurement_category": "cpu",
      "what": "usage_idle"
    },
    "value": 92.6
  }
]
```
This is example of an output which is sent to Anodot after running a pipeline with configuration above.
[Full file](https://github.com/anodot/daria/blob/master/docs/example_output/influx.json) 