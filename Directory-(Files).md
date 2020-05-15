This collector can read files from a directory. Files must be present on the same machine where agent is installed.

To make allow the agent to read the files you need to map the directory with container's volumes. Example:
```yaml
services:
  dc:
    image: anodot/streamsets:latest
    restart: on-failure
    volumes:
      - sdc-data:/data
      - /path/to/dir/on/the/host:/home/dir-name
```

All files must be named `<date>_<text>`, for example `2020-01-01_data.csv`. 
Date should represent the last timestamp in a file. It will be sent as a watermark to push data for processing

All files must arrive to the directory strictly in chronological order.

When you create a pipeline, schema is created. All metrics you push are associated with that schema.
If you edit the pipeline and schema changes, old schema and all metrics associated with it are deleted and new schema is created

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
[Pipeline config](https://github.com/anodot/daria/wiki/Pipeline-configuration-(Elasticsearch,-Directory,-Splunk).md)