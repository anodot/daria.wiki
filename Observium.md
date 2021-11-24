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
`url`      |String| yes | Observium URL
`endpoint` | String | yes | From which endpoint to collect data. Available options are: `ports`, `mempools`, `processors`, `storage`
`username` | String | yes | API username
`password` | String | yes | API password
`verify_ssl` | Boolean | no | Whether to verify SSL certificates on HTTP queries
`query_timeout` | Integer | no | HTTP query timeout

**Example**
```json
[
  {
    "type": "observium",
    "name": "observium_ports",
    "config": {
      "url": "http://some-server:8080",
      "username": "admin",
      "password": "admin",
      "endpoint": "ports"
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
`count_records` | no | Boolean | Whether to include the number of records as a separate metric, default `false`
`dimensions`  | no | Object | Which fields to use as dimensions. If not specified, default dimensions will be used, see the list below 
`values`      | no | Object | Value columns with target types. If not specified, default values will be used, see the list below
`request_params`      | no | Object | Key-value pairs to pass as query parameters when querying data in order to filter results on the Observium side. See the list of allowed parameters below
`rename_dimensions_mapping` | no | Key-value pairs that represent dimensions to be renamed and their new corresponding names
`tags` | no | Tags that will be added to all metrics
`properties` | no | Dimensions with static values that will be added to all metrics

### Allowed query parameters list
#### Ports endpoint
`location`, `device_id`, `group`, `disable`, `deleted`, `ignore`, `ifSpeed`, `ifType`, `hostname`, `ifAlias`, `ifDescr`, `port_descr_type`, `errors`, `alerted`, `state`, `cbqos`, `mac_accounting`

#### Mempools endpoint
`group_id`, `device_id`, `mempool_descr`

#### Processors endpoint
`group_id`, `device_id`, `processor_descr`

#### Storage endpoint
`group_id`, `device_id`, `storage_descr`

### Default dimensions list
#### Ports endpoint
```
['ifName', 'ifAlias', 'ifDescr', 'ifSpeed', 'sysName', 'location', 'processor_type', 'processor_name', 'Memory_Pool_ID', 'Memory_Pool_Description', 'Memory_Pool_Vendor', 'storage_description', 'storage_type']
```

#### Mempools endpoint
```
['mempool_id', 'mempool_descr', 'mempool_mib']
```

#### Processors endpoint
```
['processor_type', 'processor_descr']
```

#### Storage endpoint
```
['storage_descr', 'storage_type']
```

### Default measurements list
#### Ports endpoint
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

#### Mempools endpoint
```
{"mempool_perc": "gauge", "mempool_used": "counter", "mempool_free": "counter", "mempool_total": "counter"}
```

#### Processors endpoint
```
{"processor_usage": "gauge"}
```

#### Storage endpoint
```
{"storage_free": "counter", "storage_used": "counter", "storage_perc": "gauge"}
```

#### Example
```
[
{
    "source": "observium_storage",
    "pipeline_id": "observium_storage",
    "interval": 600,
    "dimensions": ["storage_size"],
    "values": {"storage_perc": "gauge"}
  }
]
```