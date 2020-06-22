Supported versions: Kafka  `0.10`, `0.11`, `1.0+`, `2.0+`

### Source config

- (advanced) - *Kafka version*. Allowed values: `0.10`, `0.11`, `2.0+`. Default - `2.0+`
- *Kafka broker connection string* - comma-separated list of broker URIs
- (advanced) *Kafka Configuration* - Additional Kafka properties to pass to the underlying Kafka consumer. Format - `key1:value1,key2:value2,key3:value3`. If you want to use **SASL/SSL** - you can specify this config here ([Example](https://github.com/anodot/daria/wiki/Kafka:-authentication)).
- *Topic list* - Kafka topics list
- *Number of threads* - default 1, number of threads to consume data 
- *Initial offset* - values: EARLIEST, LATEST, TIMESTAMP
- *Offset timestamp (unix timestamp in milliseconds)* - if initial offset is TIMESTAMP then specify it here
- (advanced) *Data format*. Allowed values: `JSON`, `DELIMITED`, `AVRO`. Default - `JSON`. [Data formats config examples](https://github.com/anodot/daria/wiki/Data-formats-(JSON,-CSV,-AVRO,-LOG))
- (advanced) *Change fields names* for `DELIMITED` data. Format - `key:val,key2:val2,key3:val3`
- (advanced) *Schema file path* for `AVRO` format - specify file path with json schema  
- (advanced) *Max Batch Size (records)* - how many records to send to further pipeline stages. Default - 1000 records
- (advanced) *Batch Wait Time (ms)* - how many time to wait until batch will reach it's size. Default - 1000 ms

#### Example:

```
> agent source create
Choose source (mongo, kafka, influx): kafka
Enter unique name for this source config: kafka_test_topic
Kafka broker connection string: kafka:9092,kafka2:9092
Topic list: test_topic
Number of threads [1]: 5
Initial offset (EARLIEST, LATEST, TIMESTAMP) [EARLIEST]:
Source config created
>
> agent source create -a
Choose source (mongo, kafka, influx): kafka
Enter unique name for this source config: kafka_test
Kafka version (0.10, 0.11, 2.0+) [2.0+]: 
Kafka broker connection string: kafka:9092
Kafka Configuration []: key1:value1,key2:value2,key3:value3
Topic list: test_topic,test_topic2
Number of threads [1]: 5
Initial offset (EARLIEST, LATEST, TIMESTAMP) [EARLIEST]:
Data format (JSON, DELIMITED, AVRO) [JSON]: DELIMITED
Change fields names (format - key:val,key2:val2,key3:val3): 1:time,20:dim1,31:val,37:dim2
Max Batch Size (records) [1000]:
Batch Wait Time (ms) [1000]:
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
`conf.brokerURI` | String | Yes | List of kafka brokers, separated with commas
`conf.topicList` | Array | Yes | Topic list
`conf.numberOfThreads` | Integer | No | Number of threads 
`conf.kafkaAutoOffsetReset` | String | No | When to pull data from. Valid values are: `LATAEST` - from now, 'EARLIEST' - from the begining
`conf.maxBatchSize` | Integer | No | how many records to send to further pipeline stages
`conf.maxWaitTime` | Integer | No | how many time to wait until batch will reach it's size (ms)
`conf.kafkaOptions` | Array of objects | No | Array of configs
`version` | String | no | Kafka version. Allowed values: `0.10`, `0.11`, `2.0+`. Default - `2.0+`
`conf.dataFormat` | String | no | Allowed values: `JSON`, `DELIMITED`, `AVRO`. Default - `JSON`
`csv_mapping` | object | no | Names of columns for delimited data
`conf.dataFormatConfig.avroSchemaSource` | String | no | Allowed values `SOURCE` (schema is present in data itself), `INLINE` (specify schema in `conf.dataFormatConfig.avroSchema` parameter), `REGISTRY` (Confluent schema registry)
`conf.dataFormatConfig.avroSchema` | Object | no | Avro schema (json object)
`conf.dataFormatConfig.schemaRegistryUrls` | Array | no | Schema registry urls
`conf.dataFormatConfig.schemaLookupMode` | String | no | How to look up a schema in the registry. Allowed values `SUBJECT`, `ID`, `AUTO`
`conf.dataFormatConfig.subject` | String | no | Schema subject (specify if `schemaLookupMode` is `SUBJECT`)
`conf.dataFormatConfig.schemaId` | String | no | Schema id (specify if `schemaLookupMode` is `ID`)
`conf.keyDeserializer` | String | no | Key deserializer. Allowed values: `STRING`, `CONFLUENT` 
`conf.valueDeserializer` | String | no | Value deserializer. Allowed values: `DEFAULT`, `CONFLUENT` 


`conf.kafkaOptions` object:

Property | Type | Description
---------|------|------------
`key` | String | config key, examples: `security.protocol`, `sasl.mechanism`
`value` | String | config values

All properties are required


#### Example
```json
{
  "type": "kafka",
  "name": "kafka_source",
  "config": {
    "conf.brokerURI": "kafka:9092,kafka2:9092",
    "conf.numberOfThreads": 2,
    "conf.topicList": ["test"],
    "conf.kafkaAutoOffsetReset": "LATEST",
    "conf.maxBatchSize": 1000,
    "conf.maxWaitTime": 1000,
    "conf.kafkaOptions": [{"key": "security.protocol", "value": "SASL_PLAINTEXT"}, {"key": "sasl.mechanism", "value": "PLAIN"}],
    "version": "0.10",
    "conf.dataFormat": "DELIMITED",
    "csv_mapping": {"0": "time", "1": "dim1", "2": "val"}
  }
}
```


### Pipeline config

- *Pipeline ID* - unique pipeline identifier (use a human-readable name so you could easily use it further)
- *Count records?* - to include the number of records as separate metric, default `No`
- *Measurement name* - `what` property for counting records
- (Advanced) *Is 'what' property static?* - if yes, then what property is constant (Measurement name), if no - get value for what property from data
- (Advanced) *Values array path* - Values array path
- *Value columns with target types* - key-value pairs separated with spaces, format `column_name:target_type column2_name:target_type`. A target type represents how samples of the same metric are aggregated in Anodot. Valid values are: `gauge` (average aggregation), `counter` (sum aggregation), `running_counter`. If `what` property is not static - specified target type will be used for all metrics, or specify a property name where target type is stored
- *Measurement properties names* - key-value pairs separated with spaces, format `column_name:what column2_name:whar2`. If `what` property is not static - instead of an actual `what` value specify a property name where it is stored.
- Timestamp config
    - Use kafka timestamp or take it from data it
    - *Timestamp property name*
    - *Timestamp property type* `unix`
        - `string` (must specify format)
        - `unix_ms` (unix timestamp in milliseconds)
        - `unix` (unix timestamp in seconds)
    - *Timestamp format string* - if timestamp property type is string - specify format according to this [spec](https://docs.oracle.com/javase/8/docs/api/java/text/SimpleDateFormat.html). [Test here](http://www.sdfonlinetester.info)
- *Required dimensions* - Names of properties delimited with spaces. If these fields are missing in a record, it goes to error stage. Format - `dimension1 dimension2`
- *Optional dimensions* - Names of properties delimited with spaces. These fields may be missing in a record. Format - `dimension1 dimension2`
- *Consumer group name*  - Kafka consumer group that will be used to retrieve data
- (Advanced) *Additional properties* - additional properties with static values to pass to Anodot as dimensions.  Format - `key1:value1 key2:value2 key3:value3`
- (Advanced) *Tags* - tags.  Format - `key1:value1 key2:value2 key3:value3`
- (Advanced) *Filter Condition* - Additional filtering to be applied on the data retrieved from kafka. See [Kafka Filtering](https://github.com/anodot/daria/wiki/Kafka---Filtering) page for details.

If your JSON data has nested structure you can specify path to required field with `/` sign.
#### JSON example
```json

    {
      "amount": 100,
      "transaction": {
        "type": "SALE",
        "status": "SUCCESS"
      }
    }
```

To specify these fields in pipeline config you can type `transaction/type` and `transaction/status`

#### Example:

```
> agent pipeline create
Choose source config (kafka_test) [kafka_test]: 
Pipeline ID (must be unique): test
Count records? [y/N]: y
Measurement name: transactions_count
Value columns with target types. Example - property:counter property2:gauge []: amount:gauge duration:gauge
Measurement names. Example -  property:what property2:what2 []: amount:transaction_amount duration:transaction_duration
Timestamp property name: time
Timestamp property type (string, unix, unix_ms) [unix]: unix_ms
Required dimensions [[]]: transaction/type transaction/status
Optional dimensions [[]]: location
Consumer group name [agent_kafka]:
Created pipeline test
>
> agent pipeline create -a
Choose source config (kafka_test): kafka_test
Pipeline ID (must be unique): test
Count records? [y/N]: y
Measurement name: transactions_count
Is `what` property static?: y
Values array path []: 
Value columns with target types. Example - property:counter property2:gauge []: value:agg_type
Measurement names. Example -  property:what property2:what2 []: value:name 
Timestamp property name: time
Timestamp property type (string, unix, unix_ms) [unix]: string
Timestamp format string: yyyy-MM-dd'T'HH:mm:ss.SSSZ
Required dimensions [[]]: dim1 dim2
Optional dimensions [[]]:
Consumer group name [agent_kafka]:
Additional properties []: key1:value1 key2:value2 key3:value3
Tags []: key1:value1 key2:value2 key3:value3
Created pipeline test
```

### Pipeline File config

#### Properties list
Property | Required | Property name in config file | Value type in config file | Description
---------|----------|------------------------------|---------------------------|------------
*Source* | yes | source | String | Source config name
*Pipeline ID* | yes | `pipeline_id` | String | Unique pipeline identifier (use human-readable name so you could easily use it further)
*Static what* | no | `static_what` | bool | If measurement_name is static. Default `true`
*Count records?* | no | `count_records` | bool | to include the number of records as separate metric, default false
*Values array path* | no | `values_array_path` | Values array path
*Values array filter metrics* | no | `values_array_filter_metrics` | Values array filter metrics
*Measurement name* | no | `count_records_measurement_name` | String | `what` property for counting records
*Value columns with target types* | yes | `values` | Object | Key-value pairs (`target_type`). A target type represents how samples of the same metric are aggregated in Anodot. Valid values are `gauge` (average aggregation), `counter` (sum aggregation), `running_counter`. If what property is not static - instead of an actual target type specify a property name where the target type is stored
*Measurement properties names* | yes | `measurement_names` | Object | Key-value pairs (`property:name`). If what property is not static - instead of an actual what value specify a property name where it is stored.
*Dimensions* | yes | `dimensions` | Object | Dimensions object
*Timestamp* | yes | `timestamp` | Object | Timestamp object
*Additional properties* | no | `properties` | Object with key-value pairs | Additional properties with static values to pass to Anodot as dimensions.
*Tags* | no | `tags` | Object with key-value pairs | Tags
*Filtering* | no | `filter` | Object | Filtering config
*Override source* | no | `override_source` | Object | Values from here will override the same source config values for the pipeline source

When editing pipelines only `pipeline_id` is required.

#### `value` object properties:
Property | Type | Description
---------|------|------------
`type` | String | `property` or `constant`
`value` | String | property name or constant value

All properties are required

#### `timestamp` object properties:
Property | Type | Description
---------|------|------------
`type` | String | `string`, `unix` or `unix_ms`
`name` | String | Property name
`format` | String | Specify format if timestamp type is string

Required properties are `type` and `name`

#### `dimensions` object properties:
Property | Type | Description
---------|------|------------
`required` | List of strings | These properties are always present in a record
`optional` | List of strings | These properties may be missing in a record

All properties are required

#### `filter` object properties:
Property | Type | Description
---------|------|------------
`condition` | String | filtering condition. Example `"Country" = "USA"`

#### `override_source` object properties:
Property | Type | Description
---------|------|------------
`conf.consumerGroup` | String | Kafka consumer group that is used to retrieve data

#### Example

```json
[
  {
    "source": "kafka_source",
    "pipeline_id": "test",
    "count_records_measurement_name": "clicks",
    "count_records": true,
    "values": {"amount": "gauge"},
    "measurement_names": {"amount": "name"},
    "dimensions": {
      "required": ["ver", "Country"],
      "optional": ["Exchange", "optional_dim"]
    },
    "timestamp": {
      "type": "string",
      "name": "timestamp_string",
      "format": "M/d/yyyy H:mm:ss"
    },
    "properties": {"key1": "value1", "key2": "value2", "key3": "value3"},
    "tags": {"key1": ["value1"], "key2": ["value2"], "key3": ["value3"]},
    "override_source": {
        "conf.consumerGroup": "my_group",
    }
  }
]
```