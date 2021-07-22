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
`url` | String | Yes | SNMP device URL
`read_community` | String | Yes | SNMP read community
`query_timeout` | Integer | No | Timout value for SNMP query


#### Example
```json
[
  {
    "type": "snmp",
    "name": "snmp",
    "config": {
      "url": "http://somehost:161",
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
`pipeline_id`| yes | String | Unique pipeline identifier (use human-readable name so you could easily use it further)
`interval` | yes | Integer | How often to make a query
`mibs` | yes | List | List of mibs to retrieve from a device
`values` | yes | Object | Key-value pairs (`target_type`). A target type represents how samples of the same metric are aggregated in Anodot. Valid values are `gauge` (average aggregation), `counter` (sum aggregation), `running_counter`. If what property is not static - instead of an actual target type specify a property name where the target type is stored
`measurement_names` | no | Object | Key-value pairs (`property:name`). If what property is not static - instead of an actual what value specify a property name where it is stored.
`dimensions` | no | Array | Dimensions names
`properties`| no | Object | Dimensions with static values to pass to Anodot. Object with key-value pairs
`rename_dimensions_mapping`| no | Object | Key-value pairs to rename dimensions accordingly
`tags` | no | Object | Tags. Object with key-value pairs
`transform` | no | Object | See [transformations](https://github.com/anodot/daria/wiki/Transformations) page

When editing pipelines only `pipeline_id` is required.

#### Example

```json
[
  {
    "source": "snmp",
    "pipeline_id": "snmp",
    "mibs": ["1.3.6.1.2.1.2.1.0", "1.3.6.1.2.1.1.1.0"],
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