* [Source file config](#source-file-config)
* [Pipeline file config](#pipeline-file-config)
* [Raw pipeline file config](#raw-pipeline-file-config)

### Source file config

Property | Type | Description
---------|------|------------
`type` | String | Specify source type. Value - `snmp`
`name` | String | Unique source name - also the config filename
`config` | Object | Source configuration

All properties are required

#### `config` object properties:
Property | Type | Required | Description
---------|------|----------| -----------
`url` | String | Yes | SNMP device URL
`read_community` | String | Yes | SNMP read community
`query_timeout` | Integer | No | Timeout value for SNMP query


#### Example
```json
[
  {
    "type": "snmp",
    "name": "snmp",
    "config": {
      "hosts": ["http://somehost:161"],
      "read_community": "public",
      "query_timeout": 30
    }
  }
]
```

### Pipeline File config

#### Properties list
Property | Required |  Value type | Description
---------|----------|----------------------------|------------
`source` | yes | String | Source config name
`pipeline_id`| yes | String | Unique pipeline identifier (use a human-readable name so you could easily use it further)
`interval` | yes | Integer | How often to query data, unit - seconds
`dimension_value_paths` | yes | Array | List of OIDs with dimension name that will be used as dimensions
`oids` | no | List | List of OIDS to retrieve from a device
`values` | yes | Object | Key-value pairs (`target_type`). A target type represents how samples of the same metric are aggregated in Anodot. Valid values are `gauge` (average aggregation), `counter` (sum aggregation), `running_counter` (will calculate the difference between the last value and current value)
`measurement_names` | no | Object | Key-value pairs (`property:name`)
`dimensions` | no | Array | List of OIDS that will be used as dimensions
`properties`| no | Object | Dimensions with static values to pass to Anodot. Object with key-value pairs
`rename_dimensions_mapping`| no | Object | Key-value pairs to rename dimensions accordingly
`tags` | no | Object | Tags. Object with key-value pairs
`transform` | no | Object | See [transformations](https://github.com/anodot/daria/wiki/Transformations) page

#### Example

```json
[
  {
    "source": "snmp",
    "pipeline_id": "snmp",
    "oids": ["1.3.6.1.2.1.2.1.0", "1.3.6.1.2.1.1.1.0"],
    "values": {"1.3.6.1.2.1.2.1.0": "gauge"},
    "measurement_names": {"1.3.6.1.2.1.2.1.0": "cpu_avg"},
    "dimensions": ["1.3.6.1.2.1.1.1.0"],
    "interval": "5m",
    "rename_dimensions_mapping": {"sysName": "host_name"},
    "transform": {
      "config": "dimensions/sysName,zeus.snmplabs.com,'dimensions/sysName' == 'value=zeus.snmplabs.com'"
    }
  }
]

```

### Raw pipeline file config

To create a raw pipeline use the command `agent pipeline create-raw -f path/to/config.json`

#### Properties list
Property | Required | Value type in config file | Description
---------|----------|---------------------------|------------
`source` | yes | String | Source config name
`pipeline_id` | yes | String | Unique pipeline identifier
`interval`  | yes | Integer     | Query data every N seconds
`oids` | yes | List | List of OIDS to retrieve from a device
`send_data_format` | no | String | Choose a data format in which the data will be saved to the filesystem. Possible values are: `JSON`, `DELIMITED`. Default: `DELIMITED`

#### Example:
```
[
  {
    "source": "snmp_raw",
    "pipeline_id": "snmp_raw",
    "oids": [
      "1.3.6.1.2.1.1.1.0",
      "1.3.6.1.2.1.1.2.0",
      "1.3.6.1.2.1.1.4.0"
    ],
    "interval": "5m"
  }
]

```