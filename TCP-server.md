
### Source config

- *Data format*. Allowed values: `JSON`, `DELIMITED`, `AVRO`, `LOG`. Default - `JSON`. [Data formats config examples](https://github.com/anodot/daria/wiki/Data-formats-(JSON,-CSV,-AVRO,-LOG))
- *Grok pattern definitions file path* - Specify path to a file with predefined grok patterns
- *Grok pattern* - Specify an actual grok pattern to parse the message
- *Delimited format type (CSV, CUSTOM)* - `CSV` - default, comma-separated format
- *Custom delimiter character*
- *Change fields names* for `DELIMITED` data. Format - `key:val,key2:val2,key3:val3`
- *Schema file path* for `AVRO` format - specify file path with json schema  
- *Max Batch Size (records)* - how many records to send to further pipeline stages. Default - 1000 records
- *Batch Wait Time (ms)* - how many time to wait until batch will reach it's size. Default - 1000 ms

#### Example:

```
> agent source create
Choose source (influx, kafka, mongo, mysql, postgres, elastic, tcp_server): tcp_server
Enter unique name for this source config: tcp
Ports: 9999
Data format (JSON, DELIMITED, AVRO, LOG) [JSON]: 
Source config created

> agent source create
Choose source (influx, kafka, mongo, mysql, postgres, elastic, tcp_server): tcp_server
Enter unique name for this source config: tcp_server
Ports: 9998
Data format (JSON, DELIMITED, AVRO, LOG) [JSON]: LOG
Grok pattern definitions file path []: 
Grok pattern: %{COMMONAPACHELOG}
Source config created

> agent source create
Choose source (influx, kafka, mongo, mysql, postgres, elastic, tcp_server): tcp_server
Enter unique name for this source config: tcp_csv
Ports: 9996
DE
Error: invalid choice: DE. (choose from JSON, DELIMITED, AVRO, LOG)
Data format (JSON, DELIMITED, AVRO, LOG) [JSON]: DELIMITED
Delimited format type (CSV, CUSTOM): CUSTOM
Custom delimiter character: |
Connecting to the source. Check again after 2 seconds...
...
Change fields names (format - key:val,key2:val2,key3:val3) []: 0:timestamp,2:ver,4:Country,7:Clicks
Source config created
```

### Source file config

Property | Type | Description
---------|------|------------
`type` | String | Specify source type. Value - `influx`
`name` | String | Unique source name - also the config file name
`config` | Object | Source configuration

All properties are required

#### `config` object properties:
Property | Type | Required | Description
---------|------|----------| -----------
`conf.ports` | String | Yes | List of kafka brokers, separated with commas
`conf.dataFormat` | String | no | Allowed values: `JSON`, `DELIMITED`, `AVRO`, `LOG`. Default - `JSON`
`conf.dataFormatConfig.csvFileFormat` | String | no | Allowed values: `CSV`, `CUSTOM`. Default - `CSV`
`conf.csvCustomDelimiter` | String | no | Custom delimiter
`csv_mapping` | object | no | Names of columns for delimited data
`conf.dataFormatConfig.avroSchemaSource` | String | no | Allowed values `SOURCE` (schema is present in data itself), `INLINE` (specify schema in `conf.dataFormatConfig.avroSchema` parameter), `REGISTRY` (Confluent schema registry)
`conf.dataFormatConfig.avroSchema` | Object | no | Avro schema (json object)
`conf.dataFormatConfig.schemaRegistryUrls` | Array | no | Schema registry urls
`conf.dataFormatConfig.schemaLookupMode` | String | no | How to look up a schema in the registry. Allowed values `SUBJECT`, `ID`, `AUTO`
`conf.dataFormatConfig.subject` | String | no | Schema subject (specify if `schemaLookupMode` is `SUBJECT`)
`conf.dataFormatConfig.schemaId` | String | no | Schema id (specify if `schemaLookupMode` is `ID`)
`grok_definition_file` | String | no | File with grok patterns
`conf.dataFormatConfig.grokPattern` | String | no | Grok pattern to parse the message


#### Example
```json
{
    "type": "tcp_server",
    "name": "test_tcp_csv",
    "config": {
      "conf.ports": ["9997"],
      "conf.dataFormat": "DELIMITED",
      "csv_mapping": {"0": "timestamp_unix", "2": "ver", "4": "Country", "6": "Exchange", "7": "Clicks"}
    }
}
```


### Pipeline config

- *Pipeline ID* - unique pipeline identifier (use a human-readable name so you could easily use it further)
- *Count records?* - to include the number of records as separate metric, default `No`
- *Measurement name* - `what` property for counting records
- (Advanced) *Is 'what' property static?* - if yes, then what property is constant (Measurement name), if no - get value for what property from data
- *Value columns with target types* - key-value pairs separated with spaces, format `column_name:target_type column2_name:target_type`. A target type represents how samples of the same metric are aggregated in Anodot. Valid values are: `gauge` (average aggregation), `counter` (sum aggregation). If `what` property is not static - instead of an actual target type specify a property name where target type is stored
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
- (Advanced) *Additional properties* - additional properties with static values to pass to Anodot as dimensions.  Format - `key1:value1 key2:value2 key3:value3`
- (Advanced) *Tags* - tags.  Format - `key1:value1 key2:value2 key3:value3`
- (Advanced) *Filter Condition* - Additional filtering to be applied on the data retrieved from kafka. See [Kafka Filtering](https://github.com/anodot/daria/wiki/Kafka---Filtering) page for details.

If your JSON data has nested structure you can specify path to required field with `/` sign. For example:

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
Choose source config (tcp_test) [tcp_test]: 
Pipeline ID (must be unique): test
Count records? [y/N]: y
Measurement name: transactions_count
Value columns with target types. Example - property:counter property2:gauge []: amount:gauge duration:gauge
Measurement names. Example -  property:what property2:what2 []: amount:transaction_amount duration:transaction_duration
Timestamp property name: time
Timestamp property type (string, unix, unix_ms) [unix]: unix_ms
Required dimensions [[]]: transaction/type transaction/status
Optional dimensions [[]]: location
Created pipeline test
>
> agent pipeline create -a
Choose source config (tcp_test): tcp_test
Pipeline ID (must be unique): test
Count records? [y/N]: y
Measurement name: transactions_count
Is `what` property static?: y
Value columns with target types. Example - property:counter property2:gauge []: value:agg_type
Measurement names. Example -  property:what property2:what2 []: value:name 
Timestamp property name: time
Timestamp property type (string, unix, unix_ms) [unix]: string
Timestamp format string: yyyy-MM-dd'T'HH:mm:ss.SSSZ
Required dimensions [[]]: dim1 dim2
Optional dimensions [[]]:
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
*Static what* | no | `static_what` | bool | If measurement_name is static
*Count records?* | no | `count_records` | bool | to include the number of records as separate metric, default false
*Measurement name* | no | `count_records_measurement_name` | String | `what` property for counting records
*Value columns with target types* | yes | `values` | Object | Key-value pairs (`target_type`). A target type represents how samples of the same metric are aggregated in Anodot. Valid values are gauge (average aggregation), counter (sum aggregation). If what property is not static - instead of an actual target type specify a property name where the target type is stored
*Measurement properties names* | yes | `measurement_names` | Object | Key-value pairs (`property:name`). If what property is not static - instead of an actual what value specify a property name where it is stored.
*Dimensions* | yes | `dimensions` | Object | Dimensions object
*Timestamp* | yes | `timestamp` | Object | Timestamp object
*Additional properties* | no | `properties` | Object with key-value pairs | Additional properties with static values to pass to Anodot as dimensions.
*Tags* | no | `tags` | Object with key-value pairs | Tags
*Filtering* | no | `filter` | Object | Filtering config. Example 

When editing pipelines only `pipeline_id` is required.

#### `Value` object properties:
Property | Type | Description
---------|------|------------
`type` | String | `property` or `constant`
`value` | String | property name or constant value

All properties are required

#### `Timestamp` object properties:
Property | Type | Description
---------|------|------------
`type` | String | `string`, `unix` or `unix_ms`
`name` | String | Property name
`format` | String | Specify format if timestamp type is string

Required properties are `type` and `name`

#### `Dimensions` object properties:
Property | Type | Description
---------|------|------------
`required` | List of strings | These properties are always present in a record
`optional` | List of strings | These properties may be missing in a record

All properties are required

#### `Filter` object properties:
Property | Type | Description
---------|------|------------
`condition` | String | filtering condition. Example `"Country" = "USA"`

#### Example

```json
  {
    "source": "test_tcp_csv",
    "pipeline_id": "test_tcp_csv",
    "values": {"Clicks": "gauge"},
    "measurement_names": {"Clicks": "clicks"},
    "dimensions": {
      "required": ["ver", "Country"],
      "optional": ["Exchange", "optional_dim"]
    },
    "timestamp": {
      "type": "unix",
      "name": "timestamp_unix"
    },
    "tags": {"tag1": ["tagval"], "tag2": ["tagval"]}
  }
```