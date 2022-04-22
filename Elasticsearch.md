* [Source config](#source-config)
* [Source file config](#source-file-config)
* [Using basic authentication](#using-basic-authentication)
* [Elasticsearch Query](#elasticsearch-query)
* [Pipeline config](#pipeline-config)


### Source config
- *Cluster HTTP URIs* - specify multiple URLs separated with coma
- *Index* - Optional index to define the scope of the query. Enter an index name or a pattern
- *Offset field* - must be of Elasticsearch type Date 
- *Initial offset* - Offset value to use when the pipeline starts. Elasticsearch date math expression
- *Query interval (seconds)* - Amount of time that the origin waits between queries

#### Example
```
Choose source (influx, kafka, mongo, mysql, postgres, elastic): elastic
Enter a unique name for this source config: es
Cluster HTTP URIs: http://es:9200
Connecting to the source. Check again after 2 seconds...
Successfully connected to the source
Index []: test
Offset field [timestamp]: 
Initial offset [now-3d/d]: 
Query interval (seconds) [1]: 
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
---------|------|----------| -----------
`conf.httpUris` | Array | Yes | ElasticSearch cluster URLs 
`conf.index` | String | No | Optional index to define the scope of the query. Enter an index name or a pattern
`query_interval_sec` | Integer | No | Amount of time that the origin waits between queries (seconds)
`conf.offsetField` | String | No | Offset field
`conf.initialOffset` | String | No | Offset value to use when the pipeline starts. Enter a constant or an Elasticsearch date math expression

#### Example

```json
[
  {
    "type": "elastic",
    "name": "test_elastic",
    "config": {
      "conf.httpUris": ["es:9200"],
      "conf.index": "test*",
      "query_interval_sec": 5,
      "conf.offsetField": "timestamp",
      "conf.initialOffset": "now-3d/d"
    }
  }
]
```

### Using basic authentication
If you need to use basic authentication for the ElasticSearch source, your agent version should be >= 3.37.0. To enable basic authentication, add these keys to the source configuration: `conf.useSecurity`, `conf.securityConfig.securityUser`, `conf.securityConfig.securityPassword`.
Example:
```
[
  {
    "type": "elastic",
    "name": "test_elastic",
    "config": {
      "conf.httpUris": [
        "http://es:9200"
      ],
      "conf.isIncrementalMode": true,
      "conf.index": "test",
      "conf.offsetField": "timestamp_unix_ms",
      "conf.initialOffset": "now-1595d",
      "query_interval_sec": 1,
      "conf.queryInterval": "${1 * SECONDS}",
      "conf.useSecurity": true,
      "conf.securityConfig.securityUser": "username",
      "conf.securityConfig.securityPassword": "password"
    }
  }
]
```

### Elasticsearch Query
Define the query that the origin uses to return data from Elasticsearch. You can define any valid Elasticsearch query. 
*Important note:* aggregations are not supported 

You must include both the offset field and the offset value in the Elasticsearch query. Use `${OFFSET}` to represent the offset value.

For example, let's say that you configure the timestamp field as the offset field. 
You include the offset field and offset value in the query to determine where to start reading data. 
You use the Elasticsearch date math expression now-3d/d to set the initial offset value to three days before the current time

Example of the query:
```
{
  "sort": [{"timestamp": {"order": "asc"}}],
  "query": {"range": {"timestamp": {"gt": ${OFFSET}}}}
}
```

When you run the pipeline, the query returns all documents that have a timestamp field with a value greater than three days before the current time. The query sorts the results by timestamp.


### Pipeline config
[Pipeline config](https://github.com/anodot/daria/wiki/Pipeline-configuration-(Elasticsearch,-MongoDb,-Splunk))