### Source config
- *Mysql connection string* - connection string to access the cacti MySQL database
- *Path to the directory containing rrd files* - this directory should contain all .rrd files that are used in cacti, you should provide this directory in order for the agent to be able to read data from rrd files.

```
> agent source create
Choose source (influx, kafka, mongo, ..., cacti): cacti
Enter unique name for this source config: cacti_1
Mysql connection string in format `mysql://username:pass@host:port/database`: mysql://user@mysql:3306/cacti
Path to the directory containing rrd files: /home/rrd_files/
Source config created
```

### Source file config

Property | Type | Description
---------|------|------------
`type` | String | Specify source type. Value - `cacti`
`name` | String | Unique source name
`config` | Object | Source configuration

All properties are required

#### `config` object properties:
Property | Type | Required |
---------|------|----------|
`mysql_connection_string` | String | Yes | 
`rrd_dir`                 | String | Yes |



File config example:
```json
[{
  "type": "cacti",
  "name": "cacti_file",
  "config": {
    "mysql_connection_string": "mysql://user@mysql:3306/cacti",
    "rrd_dir": "/home/rrd_dir"
  }
}]
```

### Pipeline config

- *Pipeline ID* - unique pipeline identifier (use a human-readable name so you could easily use it further)
- *Step in seconds* - this is a step using which the data will be extracted from rrd files
- *Polling interval in seconds* - how frequently the pipeline will read data from files and send it to Anodot
- *Collect since (days ago)* - you can specify this field if you want to collect historical data. Be aware, usually, RRD files store historical data with a larger step. Imagine the step is 300 and the data with such step is kept for a week. If the `collect since` value is more then a week, say 14 days, data for the first 7 days will be skipped, and only data for the last 7 days will be collected and sent to Anodot.
- *Delay (in minutes)* - if `> 0` the pipeline will collect data until `now -(minus) delay`, this can be used in cases when data gets to cacti with a delay.
- *List of hosts to exclude separated by comma* - filter out data from specified hosts, can be masked with a `*`, example: `unwanted_host_*, test_host`
- *List of data sources to exclude separated by comma* - filter out data from specified data sources, can be masked with a `*`, example: `unwanted_source_*, test_source`
- *Static dimensions* - dimensions with static values to pass to Anodot with every metric. Format - `key1:value1 key2:value2`
- *Tags* - tags that will be passed to Anodot with every metric. Format - `key1:value1 key2:value2`
- *Transformations files paths* - See [transformations](https://github.com/anodot/daria/wiki/Transformations) page
- *Dimensions to rename in format name1:alias1 name2:alias2* - if any dimension has the exact name you specified, it will be changed to the alias.


#### Example:

```
> agent pipeline create -a
Choose source config [cacti]: 
Pipeline ID (must be unique): cacti_test
Step in seconds: 300
Polling interval in seconds: 3600
Collect since (days ago) [0]: 10
Delay (in minutes) [0]: 10
List of hosts to exclude separated by comma, can be masked with * (example: testhost_*, host1) []: test_host
List of data sources to exclude separated by comma, can be masked with * (example: testsource_*, datasource1) []:
Static dimensions []: static_dimension
Tags []: USA traffic_in
Transformations files paths []: /home/cacti_transform.csv
Dimensions to rename in format name1:alias1 name2:alias2 [{}]: dsk:Disk if:Interface
Created pipeline cacti_test
```

### Pipeline File config

#### Properties list
Property | Type | Required |
---------|------|----------|
`source` | String | Yes | 
`pipeline_id` | String | Yes |
`step` | Integer | Yes |
`interval` | Integer | Yes |
`days_to_backfill` | Integer | No
`delay` | Integer | No
`properties` | Object | No
`Tags` | Object | No
`exclude_hosts` | Array of strings | Yes |
`exclude_datasources` | Array of strings | Yes |
`rename_dimensions_mapping` | Dictionary | No
`transform` | Object | No

When editing pipelines only the `pipeline_id` is required.

#### Example

```json
[{
    "source": "cacti",
    "pipeline_id": "cacti_file",
    "step": 300,
    "interval": 300,
    "exclude_hosts": [
      "host_to_exclude_1", "host_to_exclude_2"
    ],
    "rename_dimensions_mapping": {
        "dimension_name": "dimension_alias"
    }
}]
```