* [Source config](#source-config)
* [Source file config](#source-file-config)
* [Pipeline config](#pipeline-config)
* [Pipeline file config](#pipeline-file-config)
* [Filtering](#filtering)

### Source config

- *URL* - the URL of the Zabbix server in format scheme://host:port
- *Zabbix user* - user name to authenticate on the Zabbix server
- *Zabbix password* - password to authenticate on the Zabbix server
- (advanced) *Query timeout* - How much time to wait until for the response from the Zabbix server when querying data. Default - 300 sec

#### Example:

```
> agent source create -a
Choose source (mongo, kafka, ... zabbix): zabbix
Enter unique name for this source config: zabbix_source
Zabbix URL []: http://zabbix-web:8080
Zabbix username []: Admin
Zabbix password []: zabbix
Query timeout (in seconds) [300]: 90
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
Property | Type | Required
---------|------|---------
`url` | String | yes
`user` | String | yes
`password` | String | yes
`query_timeout` | Integer | no


#### Example
```json
{
    "name": "zabbix_source",
    "type": "zabbix",
    "config": {
      "url": "http://zabbix-web:8080",
      "user": "Admin",
      "password": "zabbix"
    }
}
```


### Pipeline config

- *Pipeline ID* - unique pipeline identifier (use a human-readable name so you could easily use it further)
- *File with query params* - path to the file that contains Zabbix query params
- *Collect since (days ago)* - collect data from Zabbix starting from N days ago
- *Query interval (in seconds)* - query data every N seconds
- *Count records?* - to include the number of records as a separate metric, default `No`
- *Measurement name* - `what` property for counting records
- *Value properties with target types* - key-value pairs separated by space, format `column_name:target_type column2_name:target_type`. A target type represents how samples of the same metric are aggregated in Anodot. Valid values are: `gauge` (average aggregation), `counter` (sum aggregation), `running_counter`
- *Measurement properties names* - key-value pairs separated by space, format `column_name:what`. `what` is a property name where the value is stored.
- *Dimensions* - names of properties delimited by spaces. If any of the specified dimensions is missing in the Zabbix record, it will be omitted. Format - `dimension1 dimension2`
- *Delay* - Collect data with a specified delay, e.g. the pipeline will retrieve data until `now -(minus) delay`, it will not fetch the latest data immediately. Default - 0
- (Advanced) *Transformations files paths* - Additional transformations to be applied to the data retrieved from Zabbix, see [transformations](https://github.com/anodot/daria/wiki/Transformations) page to learn more
- (Advanced) *Static dimensions* - dimensions with static values to pass to Anodot.  Format - `key1:value1 key2:value2 key3:value3`
- (Advanced) *Tags* - tags.  Format - `key1:value1 key2:value2 key3:value3`

Transformation file:


#### Example:

```
> agent pipeline create -a
Choose source config (zabbix) [zabbix]: 
Pipeline ID (must be unique): zabbix
File with query params: zabbix_query.json
Collect since (days ago) [0]: 20
Query interval (in seconds): 86400
Would you like to see the data preview? [Y/n]: n
Count records? [y/N]: y
Measurement name: counter
Value properties with target types. Example - property:counter property2:gauge []: value:gauge 
Measurement properties names. Example -  property:measure property2:measure2 []: value:memory_consumption
Dimensions [[]]: hostid
Delay (in minutes) [0]: 
Transformations files paths []: 
Static dimensions []: country:USA
Tags []: hostname:zabbix
Created pipeline zabbix
Would you like to see the result data preview? [Y/n]: n
```

### Pipeline File config

#### Properties list
Property | Required | Type | Description
---------|----------|------|--------------------
`source` | yes | String            |
`pipeline_id` | yes | String       | Unique pipeline identifier (use human-readable names)
`query` | yes | Object             |
`days_to_backfill` | no | Integer  | Collect data starting N days ago
`interval` | yes | Integer         | How often to read the data from rrd files, unit - seconds
`values` | yes | Object            |
`measurement_names` | yes | Object |
`dimensions` | no | Object         |
`tags` | no | Object               |
`properties` | no | Object         |
`delay` | no | Integer             | Amount of time to wait before fetching data, units - minutes
`filter` | no | Object             |


#### `filter` object properties:
Property | Type | Description
---------|------|------------
`condition` | String | Condition according to which values will be filtered, read more [here](https://github.com/anodot/daria/wiki/Filtering)

#### Example

```json
[{
    "source": "zabbix",
    "pipeline_id": "zabbix",
    "query": {"output": "extend","search": {"key_": "system.cpu.load"}},
    "days_to_backfill": 10,
    "interval": 86400,
    "values": {
      "value": "gauge"
    },
    "measurement_names": {
      "value": "name"
    },
    "dimensions": [
      "name",
      "hostid"
    ],
    "delay": 0,
    "filter": {
      "condition": "'hostname' != 'us-1'"
    }
}]
```

## Usage example

Example of the item data from Zabbix:
```
{
  "jsonrpc": "2.0",
  "result": [
    {
      "itemid": "23784",
      "lastvalue": "21.9",
      "hosts": [
        {
          "host": "serv-j32",
          "hostid": "963"
        }
      ],
      "name": "google.ads - Avg number of clicks - CDNetworks"
    }
  ]
}
```

Example of the history data:
```
{
    "itemid": "23412",
    "clock": "1612427672",
    "value": "20.3",
    "ns": "702204811"
}
```

Requirements:
- the `name` field contains `content provider`, `measurement name` and `service provider` separated by dashes. So measurement name and dimensions should be extracted from this field. The measurement name is at position 2, the rest are dimensions
- `server` dimension should be taken from the `host` field of `hosts`

Pipeline creation example:
```
> agent pipeline create -a
Choose source config (zabbix) [zabbix]: 
Pipeline ID (must be unique): zabbix
File with query params: query.json
Collect since (days ago) [0]:
Query interval (in seconds): 300
Would you like to see the data preview? [Y/n]: n
Count records? [y/N]: n
Value properties with target types. Example - property:counter property2:gauge []: value:gauge 
Measurement properties names. Example -  property:measure property2:measure2 []: value:what
Dimensions [[]]: content-provider service-provider server
Delay (in minutes) [0]: 
Transformations files paths []: transform.csv
Static dimensions []:
Tags []:
Created pipeline zabbix
Would you like to see the result data preview? [Y/n]: n
```

*query.json*
```
{
  "output": "extend",
  "selectHosts": "extend",
  "search": {
    "name": "google.ads"
  }
}
```

A pipeline with the name `zabbix` was created, it will use the query from the `query.json` file. It will fetch data by 5 minutes batches (300 sec). Value for every measurement will be taken from the history `value` field, and the measurement name will be taken from the `what` field, as we specified `value:what`. But as this field does not exist in the original data, we created the transform file.

*transform.csv*
```
content-provider,"str:regExCapture(name, '(.+)\\s-\\s(.+)\\s-\\s(.+)', 1)"
what,"str:regExCapture(name, '(.+)\\s-\\s(.+)\\s-\\s(.+)', 2)"
service-provider,"str:regExCapture(name, '(.+)\\s-\\s(.+)\\s-\\s(.+)', 3)"
```

The first line means the field named `content-provider` will be added to the original data. It will contain the first regex match from the `name` field (which is `google.ads` in our example). The second line will add the field `what` containing the second match (`Avg number of clicks`), and the third line - the field `service-provider` with the third match (`CDNetworks`).

So now we have the field named `what`, and the measurement name will be taken from it according to `Measurement properties names. Example -  property:measure property2:measure2 []: value:what`

The resulting data that will be sent to Anodot will look like this:
```
{
    "timestamp": 1612427672,
    "properties": {
      "content-provider": "google.ads",
      "service-provider": "CDNetworks",
      "what": "Memory",
      "target_type": "gauge",
      "server": "serv-j32"
    },
    "value": 20.3,
    "tags": {}
}
```

### Filtering
Filtering can be added when creating/editing a pipeline via file, see the [filter object](https://github.com/anodot/daria/wiki/Zabbix#filter-object-properties) section and read the [wiki page](https://github.com/anodot/daria/wiki/Filtering)