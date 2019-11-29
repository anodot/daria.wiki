You can create and edit pipelines with CLI or with file configs:

## CLI commands:
```
agent create source
agent edit source
agent create pipeline
agent edit pipeline
```
Before editing pipeline, you need to stop it first

### *Warning*: when you edit source or destination - pipeline won't be automatically updated.
To update pipeline config you need to stop it if it's running, run `agent edit pipeline` command and start pipeline again. Or execute command `agent update` to update all pipelines

## Commands for file configs:
### Source
You can create or edit multiple sources at once with a single configuration file in json format.
```
agent create source -f path/to/file.json
```
```
agent edit source -f path/to/file.json
```
The content of the file must be an array of objects. Each object represents a single source.

Specifications are available on corresponding source page in this wiki

**Example**:
```json
[
  {
    "type": "influx",
    "name": "test_influx",
    "config": {
      "host": "http://influx:8086",
      "db": "test"
    }
  },
  {
    "type": "kafka",
    "name": "test_kafka",
    "config": {
      "kafkaConfigBean.metadataBrokerList": "kafka:29092",
      "kafkaConfigBean.topic": "test"
    }
  }
]
```

### Pipelines
You can create or edit multiple pipelines at once with a configuration file in json format.
```
agent create pipeline -f path/to/file.json
```
```
agent edit pipeline -f path/to/file.json
```
The content of the file must be an array of objects. Each object represents single pipeline.

**Example**:
```json
[
  {
    "source": "test_influx",
    "pipeline_id": "test_influx_pipeline",
    "measurement_name": "cpu_test",
    "value": ["usage_active", "usage_idle"],
    "dimensions": ["cpu", "host", "zone"]
  },
  {
    "source": "test_mongo",
    "pipeline_id": "test_mongo_pipeline",
    "measurement_name": "clicks",
    "value": {
      "type": "constant",
      "value": "1"
    },
    "dimensions": {
      "required": ["ver", "Country"],
      "optional": ["Exchange", "optional_dim"]
    },
    "timestamp": {
      "type": "string",
      "name": "timestamp_string",
      "format": "M/d/yyyy H:mm:ss"
    },
    "target_type": "counter",
    "properties": {"test": "val"}
  }
]
```
Specifications are available on corresponding source page in this wiki

 