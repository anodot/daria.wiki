* [Source config](#source-file-config)
* [Pipeline config](#pipeline-file-config)
* [Default dimensions](#default-dimensions-list)
* [Default measurements](#default-measurements-list)
* [Configuration of dimensions, measurements and tags](#configuration-of-dimensions-measurements-and-tags)
* [Transformation functions](#transformation-functions)
* [Lookup transformations](#lookup-transformations)

Observium integration extracts data from the Observium MySQL database, it stores only the latest values, so extracting historical data is not available.

### Source file config

Property | Type
---------|-----
`type` | String
`name` | String
`config` | Object

All properties are required

#### `config` object properties:
Property | Type | Required | Description
---------|------|----------|------------
`host`     | String | yes | Observium MySQL database host
`port`     | String | no | Observium MySQL port
`username` | String | no | Observium MySQL username
`password` | String | no | Observium MySQL password
`databse`  | Boolean | yes | Observium MySQL database name

**Example**
```json
[
  {
    "type": "observium",
    "name": "observium",
    "config": {
      "host": "mysql",
      "port": "3306",
      "username": "root",
      "database": "observium"
    }
  }
]
```

### Pipeline File config

#### Properties list
Property | Required | Value type in config file | Description
---------|----------|---------------------------|------------
`source`      | yes | String   | Source config name
`pipeline_id` | yes | String   | Unique pipeline identifier
`interval`    | yes | Integer  | Query data every N seconds
`delay`       | no  | Integer  | Delay in minutes
`query`       | yes | String   | A MySQL query to extract data from the database
`default_values_type` | no | String | If this field is specified, you can omit specifying measurements and dimensions, a list of default measurements and dimensions will bu used. Possible values: ports, mempools, processors, storage. See the list of default values below
`dimensions`  | no  | Object | Which fields to use as dimensions. If not specified, default dimensions will be used, see the list below 
`dimension_configurations` | no | Object | A configuration that describes how to create dimensions, see the ... to learn more
`values`      | no  | Object | Value columns with target types. If not specified, default values will be used, see the list below
`measurement_configurations` | no | Object | A configuration that describes how to create measurements, see the ... to learn more
`tags`        | no  | Tags that will be added to all metrics
`tag_configurations` | no | Object | A configuration that describes how to create tags, see the ... to learn more
`timestamp`   | yes | Object | An object describing how to extract the timestamp from data. Contains `name` and `type` fields. `name` - column name where the timestamp is stored. `type` - only `unix` is supported currently
`properties`  | no  | Dimensions with static values that will be added to all metrics


### Default dimensions list
#### Ports
```
['ifName', 'ifAlias', 'ifDescr', 'ifSpeed', 'sysName', 'location', 'processor_type', 'processor_name', 'Memory_Pool_ID', 'Memory_Pool_Description', 'Memory_Pool_Vendor', 'storage_description', 'storage_type']
```

#### Mempools
```
['mempool_id', 'mempool_descr', 'mempool_mib']
```

#### Processors
```
['processor_type', 'processor_descr']
```

#### Storage
```
['storage_descr', 'storage_type']
```

### Default measurements list
#### Ports
```
{
    "ifInUcastPkts": "counter",
    "ifInUcastPkts_rate": "counter",
    "ifOutUcastPkts": "counter",
    "ifOutUcastPkts_rate": "counter",
    "ifInErrors": "counter",
    "ifInErrors_rate": "counter",
    "ifOutErrors": "counter",
    "ifOutErrors_rate": "counter",
    "ifOctets_rate": "counter",
    "ifUcastPkts_rate": "counter",
    "ifErrors_rate": "counter",
    "ifInOctets": "counter",
    "ifInOctets_rate": "counter",
    "ifOutOctets": "counter",
    "ifOutOctets_rate": "counter",
    "ifInOctets_perc": "gauge",
    "ifOutOctets_perc": "gauge",
    "ifInNUcastPkts": "counter",
    "ifInNUcastPkts_rate": "counter",
    "ifOutNUcastPkts": "counter",
    "ifOutNUcastPkts_rate": "counter",
    "ifInBroadcastPkts": "counter",
    "ifInBroadcastPkts_rate": "counter",
    "ifOutBroadcastPkts": "counter",
    "ifOutBroadcastPkts_rate": "counter",
    "ifInMulticastPkts": "counter",
    "ifInMulticastPkts_rate": "counter",
    "ifOutMulticastPkts": "counter",
    "ifOutMulticastPkts_rate": "counter",
    "port_mcbc": "counter",
    "ifInDiscards": "counter",
    "ifInDiscards_rate": "counter",
    "ifOutDiscards": "counter",
    "ifOutDiscards_rate": "counter",
    "ifDiscards_rate": "counter"
}
```

#### Mempools
```
{"mempool_perc": "gauge", "mempool_used": "counter", "mempool_free": "counter", "mempool_total": "counter"}
```

#### Processors
```
{"processor_usage": "gauge"}
```

#### Storage
```
{"storage_free": "counter", "storage_used": "counter", "storage_perc": "gauge"}
```

#### Pipeline configuration example
```
[
{
    "source": "observium",
    "pipeline_id": "observium_mempools",
    "interval": 3600,
    "default_values_type": "mempools",
    "lookups": {
      "STATES": {
        "type": "file",
        "path": "/home/user/states.csv",
        "format": "CSV"
      }
    },
    "dimensions": [
      "Memory_Pool_ID",
      "Memory_Pool_Description",
      "Memory_Pool_Vendor",
      "Vendor"
    ],
    "dimension_configurations": {
      "Vendor": {
        "value_path": "vendor",
        "transformations": [
          {
            "type": "function",
            "name": "regex_substring",
            "args": ["(.+)\\..+", "\\g<1>"]
          }
        ]
      },
      "Memory_Pool_ID": {
        "value_path": "mempool_id"
      },
      "Memory_Pool_Description": {
        "value_path": "mempool_descr"
      },
      "Memory_Pool_Vendor": {
        "value_path": "mempool_mib"
      }
    },
    "query": "select m.*, d.sysName, dl.location, ml.vendor from mempools m join devices d on d.device_id = m.device_id join devices_locations dl on dl.device_id = m.device_id join mempools_lookup ml on ml.mempool_id = m.mempool_id and ml.device_id = m.device_id"
  }
]
```

### Configuration of dimensions, measurements and tags

With Observium integration, we introduced a new way of configuring dimensions, measurements and tags, it is done by adding a configuration with corresponding keys `measurements_configurations`, `dimension_configurations`, `tag_configurations`.

Here's an example of such configuration:
```
"dimension_configurations": {
  "DESTINATION_STATE": {
    "value_path": "port_label",
    "transformations": [
      {
        "type": "function",
        "name": "to_upper"
      },
      {
        "type": "lookup",
        "name": "DEST_GROUP_CATEGORY",
        "key": "ABBREVIATION",
        "value": "STATE",
        "compare_function": "contains",
        "default": "other",
        "strict": false
      }
    ]
  }
}
```

The structure of this config is the next:
1. `DESTINATION_STATE` - is the final name of the field (tag, dimension or measurement; in this case it's a dimension) that will be sent to Anodot.
2. The config might contain two keys: `value_path` and `transformations`.
  
  `value_path` - is the name of a field from which the value will be extracted. As an example, the `ports` table in the Observium database contains the column `port_label`. You must specify this column in your MySQL query and a value for the dimension `DESTINATION_STATE` will be taken from this column
  
  `transformations` - specify a list of transformations that will be applied to the extracted value in order they are listed. As an example, you might want to send the extracted value in upper case, extract a part of a substring from it, or transform the value to bytes if it's stored in bits.
  Every transformation is an object, it must contain the `type` key. Possible values are `function` and `lookup`.

#### Transformation functions
A function configuration must have a `name` field that contains a function name to be applied to a value and might contain the `args` field, which contains a list of arguments to be passed to a function. For example, to divide a value by 8 write:
```
{
  "type": "function",
  "name": "divide",
  "args": [8]
}
```

#### List of supported transformation functions:

`to_upper()` - Make a string uppercase. Example:
```
{
  "type": "function",
  "name": "to_upper"
}
```

`regex_substring(pattern, repl)` Extract a substring using a regex. Example, get the first group of the regex that matches everything after the dot:
```
{
  "type": "function",
  "name": "regex_substring",
  "args": [".+\\.(.+)", "\\g<1>"]
}
```

`divide(denominator: int|float)` - divide a value. Example:
```
{
  "type": "function",
  "name": "divide",
  "args": [8]
}
```


### Lookup transformations

Lookup transformations are used to take the original value and find a value that corresponds to it in a predefined mapping that exists somewhere. Currently, only lookup in a CSV file is supported.

As an example, there might be a CSV file that contains state abbreviations and full names, like
```
Abbreviation,Full_name
KS,Kansas
IA,Iowa
```

If the data from the Observium database contains only abbreviations, they can be substituted with a full name using lookups. To do that you will need such a configuration:
```
{
  "type": "lookup",
  "name": "STATES",
  "key": "Abbreviation",
  "value": "Full_name",
  "compare_function": "equals",
  "default": "other"
}
```

This lookup will compare the original value, like `IA`, with values from the `Abbreviation` column of the `states.csv` file using the `equals` function, and if the value is found, will return the corresponding value from the `Full_name` column. If it wasn't found - the `other` string will be returned as a default value.

#### Lookup compare functions
`equals` - return only values with the exact match

`startswith` - match to keys that start with a provided value

`contains` - match to keys that have a provided value as a substring

`regex_contains` - match a provided value to keys as a regular expression


Additionally, the lookup with the name `STATES` must be configured under the key `lookups` at the root of the pipeline configuration (see the example of the [pipeline configuration example](#pipeline-configuration-example). Example:
```
"STATES": {
  "type": "file",
  "path": "/home/user/observium/states.csv",
  "format": "CSV"
}
```