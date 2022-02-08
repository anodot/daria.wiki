This collector can read files from a directory. Files must be present on the same machine where the agent is installed.

To allow the agent to read the files you need to map the directory with the container's volumes. Example:
```yaml
services:
  dc:
    image: anodot/streamsets:latest
    restart: on-failure
    volumes:
      - sdc-data:/data
      - /path/to/dir/on/the/host:/home/dir-name
```

All files must be named in ascending order, for example, an older file will have the name `some-name-2022-01-01.csv`, a newer file will have the name `some-name-2022-01-02.csv`, thus the pipeline will be able to distinguish in what order files must be processed.
A single file must contain data only for a single [time bucket](https://support.anodot.com/hc/en-us/articles/360012367700-Data-Aggregation-per-Time-scale). After processing a single file the bucket will be flushed and data will be available for processing and seen in the UI. Note that bucket flushing is a scheduled process and you may need to wait some time until you will be able to see it in the UI.

All files must arrive in the directory strictly in chronological order.

When you create a pipeline, the schema is created. All metrics you push are associated with that schema.
If you edit the pipeline schema changes as well, the old schema and all metrics associated with it are deleted and the new schema is created

### Source config
- *Directory path* - path to the directory inside the container (in the example above it's `/home/dir-name`)
- *File name pattern* - Files which names match this pattern ([GLOB](https://facelessuser.github.io/wcmatch/glob/)) the agent will read 
- *Data format*. Allowed values: `JSON`, `DELIMITED`, `AVRO`, `LOG`. Default - `JSON`. [Data formats config examples](https://github.com/anodot/daria/wiki/Data-formats-(JSON,-CSV,-AVRO,-LOG))
- *Grok pattern definitions file path* - Specify path to a file with predefined grok patterns
- *Grok pattern* - Specify an actual grok pattern to parse the message
- *Delimited format type (CSV, CUSTOM)* - `CSV` - default, comma-separated format
- *Custom delimiter character*
- *Change fields names* for `DELIMITED` data. Format - `key:val,key2:val2,key3:val3`
- *Schema file path* for `AVRO` format - specify file path with json schema  
- *Max Batch Size (records)* - how many records to send to further pipeline stages. Default - 1000 records
- *Batch Wait Time (ms)* - how many time to wait until batch will reach it's size. Default - 1000 ms

```
> agent source create
Choose source (influx, kafka, mongo, mysql, postgres, elastic, splunk, directory): directory
Enter unique name for this source config: directory
Directory path: /home/test
File name pattern [*]: *.csv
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
`type` | String | Specify source type. Value - `directory`
`name` | String | Unique source name - also the config file name
`config` | Object | Source configuration

All properties are required

#### `config` object properties:
Property | Type | Required | Description
---------|------|----------| -----------
`conf.spoolDir` | String | Yes | Path to the directory inside the container (in the example above it's `/home/dir-name`)
`conf.filePattern` | String | Yes |  Files which names match this pattern ([GLOB](https://facelessuser.github.io/wcmatch/glob/)) the agent will read 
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


File config example:
```json
[
  {
    "type": "directory",
    "name": "test_dir_json",
    "config": {
      "conf.spoolDir": "/home/test-directory-collector",
      "conf.filePattern": "*.csv",
      "conf.dataFormat": "DELIMITED",
      "csv_mapping": {"0": "first_column_name", "1": "second_column_name"},
      "conf.dataFormatConfig.csvFileFormat": "CUSTOM",
      "conf.dataFormatConfig.csvCustomDelimiter": "|"
    }
  }
]
```

### Pipeline config

- *Pipeline ID* - unique pipeline identifier (use a human-readable name so you could easily use it further)
- *Query file path* - path to the file with a search query
- *Count records?* - to include the number of records as a separate metric, default `No`
- *Measurement name* - `what` property for counting records
- (Advanced) *Is 'what' property static?* - if yes, then what property is constant (Measurement name), if no - get value for what property from data
- *Value columns with target types* - key-value pairs separated with spaces, format `column_name:target_type column2_name:target_type`. A target type represents how samples of the same metric are aggregated in Anodot. Valid values are: `gauge` (average aggregation), `counter` (sum aggregation). If `what` property is not static - instead of an actual target type specify a property name where the target type is stored
- *Measurement properties names* - key-value pairs separated with spaces, format `column_name:what column2_name:whar2`. If `what` property is not static - instead of an actual `what` value specify a property name where it is stored.
- Timestamp config
    - *Timestamp property name*
    - *Timestamp property type* `unix`
        - `string` (must specify format)
        - `unix_ms` (unix timestamp in milliseconds)
        - `unix` (unix timestamp in seconds)
        - `datetime` date type in elasticsearch
    - *Timestamp format string* - if timestamp property type is string - specify format according to this [spec](https://docs.oracle.com/javase/8/docs/api/java/text/SimpleDateFormat.html). [Test here](http://www.sdfonlinetester.info)
    - *Timezone* - if the timestamp property type is string you can specify a timezone for it (e.g. Europe/London), UTC by default.
- *Required dimensions* - Names of properties delimited with spaces. If these fields are missing in a record, it goes to error stage. Format - `dimension1 dimension2`
- *Optional dimensions* - Names of properties delimited with spaces. These fields may be missing in a record. Format - `dimension1 dimension2`
- (Advanced) *Static dimensions* - additional dimensions with static values to pass to Anodot.  Format - `key1:value1 key2:value2 key3:value3`
- (Advanced) *Tags* - tags.  Format - `key1:value1 key2:value2 key3:value3`
- *Flush bucket size* - Valid values: `1m`, `5m`, `1h`, `1d`, `1w`. A bucket to flush after processing a single file

If your JSON data has a nested structure you can specify the path to the required field with the `/` sign. For example:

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
Choose source config (elastic_test) [elastic_test]: 
Pipeline ID (must be unique): test
Query file path: query.json
Count records? [y/N]: y
Measurement name: transactions_count
Value columns with target types. Example - property:counter property2:gauge []: amount:gauge duration:gauge
Measurement names. Example -  property:what property2:what2 []: amount:transaction_amount duration:transaction_duration
Timestamp property name: time
Timestamp property type (string, unix, unix_ms) [unix]: unix_ms
Required dimensions [[]]: transaction/type transaction/status
Optional dimensions [[]]: location
Flush bucket size (1m, 5m, 1h, 1d, 1w): 1d
Created pipeline test
>
> agent pipeline create -a
Choose source config (elastic_test): elastic_test
Pipeline ID (must be unique): test
Query file path: query.json
Count records? [y/N]: y
Measurement name: transactions_count
Is `what` property static?: y
Value columns with target types. Example - property:counter property2:gauge []: value:agg_type
Measurement names. Example -  property:what property2:what2 []: value:name 
Timestamp property name: time
Timestamp property type (string, unix, unix_ms) [unix]: string
Timestamp format string: yyyy-MM-dd'T'HH:mm:ss.SSSZ
Timezone (UTC): Europe/Berlin
Required dimensions [[]]: dim1 dim2
Optional dimensions [[]]:
Static dimensions []: key1:value1 key2:value2 key3:value3
Tags []: key1:value1 key2:value2 key3:value3
Flush bucket size (1m, 5m, 1h, 1d, 1w): 1d
Created pipeline test
```

### Pipeline File config

#### Properties list
Property | Required | Property name in config file | Value type in config file | Description
---------|----------|------------------------------|---------------------------|------------
*Source* | yes | source | String | Source config name
*Pipeline ID* | yes | `pipeline_id` | String | Unique pipeline identifier (use a human-readable name so you could easily use it further)
*Query file path* | Yes | `query_file` | String | Path to the file with a search query
*Static what* | no | `static_what` | bool | If measurement_name is static
*Count records?* | no | `count_records` | bool | to include the number of records as a separate metric, default false
*Measurement name* | no | `count_records_measurement_name` | String | `what` property for counting records
*Value columns with target types* | yes | `values` | Object | Key-value pairs (`target_type`). A target type represents how samples of the same metric are aggregated in Anodot. Valid values are gauge (average aggregation), counter (sum aggregation). If what property is not static - instead of an actual target type specify a property name where the target type is stored
*Measurement properties names* | yes | `measurement_names` | Object | Key-value pairs (`property:name`). If what property is not static - instead of an actual what value specify a property name where it is stored.
*Dimensions* | yes | `dimensions` | Object | Dimensions object
*Timestamp* | yes | `timestamp` | Object | Timestamp object
*Static dimensions* | no | `properties` | Object with key-value pairs | Dimensions with static values to pass to Anodot.
*Flush bucket size* | yes | `flush_bucket_size` | String | Valid values: `1m`, `5m`, `1h`, `1d`, `1w`. A bucket to flush after processing a single file
*Timezone* | no | `timezone` | String | A timezone of a timestamp field if its type is string, e.g. Europe/London, default UTC
*Transform script* | no | `transform_script` | Object | A python script that can be used to apply any kind of transformations to the original data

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

#### `transform_script` object properties:
Property | Type | Description
---------|------|------------
`file` | String | Path to the python script 

All properties are required

#### Example

```json
[{
    "source": "test_directory",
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
      "format": "M/d/yyyy HH:mm:ss"
    },
    "properties": {"key1": "value1", "key2": "value2", "key3": "value3"},
    "tags": {"key1": "value1", "key2": "value2", "key3": "value3"},
    "flush_bucket_size": "1d",
    "transform_script": {
      "file": "/path/to/script.py"
    }
}]
```

### Transformation script

#### Example
Input data:
```json
[
{"timestamp_unix" : 1512867600, "AdType" : "Display", "metric": "clicks.display", "Clicks" : 6784},
{"timestamp_unix" : 1512871200, "AdType" : "Display", "metric": "clicks.display", "Clicks" : 6839},
{"timestamp_unix" : 1512874800, "AdType" : "Search", "metric": "clicks.search", "Clicks" : 4500},
{"timestamp_unix" : 1512878400, "AdType" : "Display", "metric": "clicks.display", "Clicks" : 3984},
{"timestamp_unix" : 1512882000, "AdType" : "Search", "metric": "clicks.search", "Clicks" : 7235},
{"timestamp_unix" : 1512885600, "AdType" : "Display", "metric": "clicks.display", "Clicks" : 8744},
{"timestamp_unix" : 1512889200, "AdType" : "Display", "metric": "clicks.display", "Clicks" : 7427}
]

```

For example, we want to replace `clicks.` in the metric field. We can do it using regex

```python
import re

for record in sdc.records:
    record.value['metric'] = re.sub(r'^clicks.', '', a)
```


```json
[{
    "source": "test_directory",
    "pipeline_id": "test",
    "values": {"Clicks": "gauge"},
    "measurement_names": {"Clicks": "clicks"},
    "dimensions": {
      "required": ["AdType", "metric"]
    },
    "timestamp": {
      "type": "unix",
      "name": "timestamp_unix"
    },
    "properties": {"ver": 1},
    "flush_bucket_size": "1d",
    "transform_script": {
      "file": "/path/to/script.py"
    }
}]

```
