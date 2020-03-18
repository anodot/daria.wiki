# JSON 

Source config:
```json
{
    "type": "kafka",
    "name": "source_name",
    "config": {
        "conf.dataFormat": "JSON"
    }
}
```

# Delimited (CSV)

### Default CSV format (delimiter - `,`)
Source config:
```json
{
    "type": "kafka",
    "name": "source_name",
    "config": {
        "conf.dataFormat": "DELIMITED",
        "csv_mapping": {"0": "first_column_name", "1": "second_column_name"}
    }
}
```

### Using custom delimiter
Source config:
```json
{
    "type": "kafka",
    "name": "source_name",
    "config": {
        "conf.dataFormat": "DELIMITED",
        "csv_mapping": {"0": "first_column_name", "1": "second_column_name"},
        "conf.dataFormatConfig.csvFileFormat": "CUSTOM",
        "conf.dataFormatConfig.csvCustomDelimiter": "|"
    }
}
```


# AVRO

### Schema is provided in the message
Source config:
```json
{
    "type": "kafka",
    "name": "source_name",
    "config": {
        "conf.dataFormat": "AVRO",
        "conf.dataFormatConfig.avroSchemaSource": "SOURCE"
    }
}
```

### Provide schema in the config
Source config:
```json
{
    "type": "kafka",
    "name": "source_name",
    "config": {
        "conf.dataFormat": "AVRO",
        "conf.dataFormatConfig.avroSchemaSource": "INLINE",
        "conf.dataFormatConfig.avroSchema": {
            "type": "record",
            "name": "test",
            "namespace": "test",
            "doc": "Test",
            "fields": [
                {
                    "name": "age",
                    "type": {
                         "type": "integer"
                    },
                    "doc": "age"
                }
            ]
        }
    }
}
```

### Use Confluent schema registry 

#### Lookup schema by subject
Source config:
```json
{
    "type": "kafka",
    "name": "source_name",
    "config": {
        "conf.dataFormat": "AVRO",
        "conf.dataFormatConfig.avroSchemaSource": "REGISTRY",
        "conf.dataFormatConfig.schemaRegistryUrls": ["http://url.to.registry"],
        "conf.dataFormatConfig.schemaLookupMode": "SUBJECT",
        "conf.dataFormatConfig.subject": "subject_name"
    }
}
```

#### Lookup schema by static ID
Source config:
```json
{
    "type": "kafka",
    "name": "source_name",
    "config": {
        "conf.dataFormat": "AVRO",
        "conf.dataFormatConfig.avroSchemaSource": "REGISTRY",
        "conf.dataFormatConfig.schemaRegistryUrls": ["http://url.to.registry"],
        "conf.dataFormatConfig.schemaLookupMode": "ID",
        "conf.dataFormatConfig.schemaId": 123
    }
}
```

#### Schema ID is embedded in each message
Source config:
```json
{
    "type": "kafka",
    "name": "source_name",
    "config": {
        "conf.dataFormat": "AVRO",
        "conf.dataFormatConfig.avroSchemaSource": "REGISTRY",
        "conf.dataFormatConfig.schemaRegistryUrls": ["http://url.to.registry"],
        "conf.dataFormatConfig.schemaLookupMode": "AUTO",
        "conf.keyDeserializer": "CONFLUENT",
        "conf.valueDeserializer": "CONFLUENT"
    }
}
```

# LOG
Source config:
```json
{
  "type": "tcp_server",
  "name": "test_tcp_log",
  "config": {
    "conf.dataFormat": "LOG",
    "grok_definition_file": "/path/to/file/with/grok/patterns",
    "conf.dataFormatConfig.grokPattern": "%{TIMESTAMP:timestamp} %{WORD:Exchange} %{NUMBER:Clicks}"
  }
}
```

More info on parsing logs: [How to parse logs with grok patterns](https://github.com/anodot/daria/wiki/Parsing-log-messages-with-grok-patterns)