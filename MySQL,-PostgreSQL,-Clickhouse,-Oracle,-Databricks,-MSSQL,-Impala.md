* [Source file config](#source-file-config)
* [Pipeline file config](#pipeline-file-config)
* [Raw pipeline file config](#raw-pipeline-file-config)
* [Transformation scripts and dynamic tags](#transformation-scripts-and-dynamic-tags)

Supported versions: MySQL 5.7+, MySQL 8.0+, PostgreSQL 9.4+, Clickhouse, Oracle 12+, Impala 1.4.0+ 

### System requirements
4 CPU and 2.5 Gb RAM for 2000 records per second. Minimum RAM required: 4GB

### Source CLI config

* *Connection string* - format: `mysql://user@host:port/database`, `postgresql://user@host:port/database`, `clickhouse://clickhouse:8123/database`, `impala://host:port/database`
* *Username*
* *Password*

#### Example:
- no password
```
> agent source create
Choose source (influx, kafka, mongo, mysql): mysql
Enter a unique name for this source config: mysql_source
Connection string: mysql://root@mysql:3306/test
Username []: 
Password []:
Source config created
```
- use password (**do not specify the username in the connection string**)
```
> agent source create
Choose source (influx, kafka, mongo, mysql): mysql
Enter a unique name for this source config: mysql_source
Connection string: mysql://mysql:3306/test
Username []: root
Password []: password
Source config created
```

### Source file config

Property | Type | Description
---------|------|------------
`type` | String | Specify source type. Value - `mysql`
`name` | String | Unique source name - also the config file name
`config` | Object | Source configuration

All properties are required

#### `config` object properties:
Property | Type | Description
---------|------|------------
`connection_string` | String | Format: `mysql://user@host:port/database`, for Oracle `oracle:thin:@<host>:<port>:<sid>`
`hikariConfigBean.useCredentials` | Bool | If true - use username and password for authentication (default false)
`hikariConfigBean.username` | String | Username
`hikariConfigBean.password` | String | Password

`connection_string` is required


#### Example
- No password
```json
{
  "name": "mysql_source",
  "type": "mysql",
  "config": {
    "connection_string": "mysql://root@mysql:3306/test",
    "hikariConfigBean.username": "",
    "hikariConfigBean.password": "",
    "hikariConfigBean.useCredentials": false
  }
}
```
- use password (**do not specify the username in the connection string**)
```json
{
  "name": "mysql_source",
  "type": "mysql",
  "config": {
    "connection_string": "mysql://mysql:3306/test",
    "hikariConfigBean.username": "root",
    "hikariConfigBean.password": "password",
    "hikariConfigBean.useCredentials": true
  }
}
```

#### Oracle example:
```json
{
  "name": "oracle_db",
  "type": "oracle",
  "config": {
    "connection_string": "oracle:thin:@host:1521:ORCL",
    "hikariConfigBean.username": "admin",
    "hikariConfigBean.password": "admin",
    "hikariConfigBean.useCredentials": true
  }
}
```

#### Microsoft SQL Server example:
```json
[
  {
    "type": "mssql",
    "name": "test_mssql",
    "config": {
      "connection_string": "sqlserver://host:1433;database=test",
      "hikariConfigBean.useCredentials": true,
      "hikariConfigBean.username": "user",
      "hikariConfigBean.password": "password"
    }
  }
]
```

#### Databricks example:
```json
[
  {
    "type": "databricks",
    "name": "test_bricks",
    "config": {
      "connection_string": "spark://host:443/schema;transportMode=http;ssl=1;httpPath=sql/protocolv1/o/111/1128-32423;AuthMech=3;UID=token;PWD=token",
      "hikariConfigBean.autoCommit": true
    }
  }
]
```

#### Impala example:
```json
{
  "name": "impala_source",
  "type": "impala",
  "config": {
    "connection_string": "impala://<host>:<port>/<db_name>",
    "hikariConfigBean.username": "user",
    "hikariConfigBean.password": "password",
    "hikariConfigBean.useCredentials": true
  }
}
```

Option `hikariConfigBean.autoCommit": true` - is required for databrics.
How to get a connection string see [here](https://docs.databricks.com/integrations/bi/jdbc-odbc-bi.html#jdbc-configuration-and-connection-parameters) (remove `jdbc:` from the beginning)


### Pipeline File config

#### Properties list
Property | Required | Property name in config file | Value type in config file | Description
---------|----------|------------------------------|---------------------------|------------
*Source* | yes | source | String | Source config name
*Pipeline ID* | yes | `pipeline_id` | String | Unique pipeline identifier (use a human-readable name so you could easily use it further)
*Query* | yes | `query` | String | Query. Please always add `{TIMESTAMP_CONDITION}` constant to the where clause so the agent can make queries based on the timestamp 
*Collect since*     | yes | `days_to_backfill`     | Integer                   | Collect data starting N days ago
*Query interval*    | yes | `interval`             | Integer                   | Query data every N seconds
*Delay*             | no  | `delay`                | Integer                   | Seconds, Collect data with a specified delay, e.g. the pipeline will retrieve data until `now -(minus) delay`, it will not fetch the latest data immediately
*Values* | yes | `values` | object | Key-value pairs. A target type represents how samples of the same metric are aggregated in Anodot. Valid values are: `gauge` (average aggregation), `counter` (sum aggregation). If the `what` property is not static - instead of an actual target type specify a property name where the target type is stored
*Values units* | no | `units` | Object | Key-value pairs (`value:unit`). The value must be from the values column, units can be any.
*Count records?* | no | `count_records` | Bool | to include the number of records as a separate metric, default `false`
*Records counter measurement name* | no | `count_records_measurement_name` | String | `what` property for counting records
*Dimensions* | yes | `dimensions` | List of strings | Names of columns that will be used as dimensions, columns may only be strings. These fields may be missing in a record
*Timestamp* | yes | `timestamp` | Object | Names of columns that will be used as dimensions, columns may only be strings
*Static dimensions* | no | `properties` | Object with key-value pairs | Dimensions with static values to pass to Anodot.
*Tags* | no | `tags` | Object with key-value pairs | Tags
*Use schema* | no | `use_schema` | Boolean | Should the pipeline use schema to send metrics to Anodot. Default - true
*Transform script* | no | `transform_script` | Object | A JS script that can be used to apply any kind of transformation to the original data
*Watermark in local timezone* | no | `watermark_in_local_timezone` | Boolean | If the watermark should be calculated based on the local timezone. This option is needed if your Anodot account timezone is not UTC, but your local timezone. Default - `false`
*Missing Data Interval* | no | `query_missing_data_interval` | Integer | Interval (in seconds) for queries for the data points that are probably missing in previous *Query interval*. Agent will not backfill missing *Query interval* if they are loaded later after subsequent *Query interval* exist in Anodot
*Notifications* | no | `notifications` | object | See [notifications](https://github.com/anodot/daria/wiki/Notification-configuration) page

#### `Timestamp` object properties:
Property | Type | Description
---------|------|------------
`type` | String | `string`, `unix` or `unix_ms`
`name` | String | Property name

All properties are required

#### `transform_script` object properties:
Property | Type | Description
---------|------|------------
`file` | String | Path to the python script 


#### Examples

**Simple**:
```json
[
  {
    "source": "test_mysql",
    "pipeline_id": "test_mysql_file_short",
    "values": {"Clicks": "gauge","Impressions": "gauge"},
    "units": {"Clicks": "click_unit","Impressions": "impression_unit"},
    "target_types": ["gauge", "gauge"],
    "dimensions": ["AdSize", "Country"],
    "timestamp": {
      "type": "unix_ms",
      "name": "timestamp_unix_ms"
    },
    "interval": 86400,
    "delay": 3600,
    "query": "SELECT * FROM test WHERE {TIMESTAMP_CONDITION} AND Country = 'USA'",
    "use_schema": true,
    "transform_script": {
      "file": "/path/to/file/transform.js"
    }
  },
  {
    "source": "test_mysql",
    "pipeline_id": "test_mysql_file_full",
    "values": {"Clicks": "gauge","Impressions": "gauge"},
    "units": {"Clicks": "click_unit","Impressions": "impression_unit"},
    "dimensions": ["AdSize", "Country"],
    "timestamp": {
      "type": "datetime",
      "name": "timestamp_datetime"
    },
    "properties": {"key1": "val1", "key2":  "val2"},
    "tags": {"key1": "val1", "key2":  "val2"},
    "interval": 86400,
    "delay": 3600,
    "query": "SELECT * FROM test WHERE {TIMESTAMP_CONDITION} AND Country = 'USA'",
    "timezone": "Europe/London"
  }
]
```


### Raw pipeline file config

Raw pipelines are designed specifically for test purposes only. Raw pipelines could be configured before standard pipeline usage. With this kind of pipelines, You can see what data is returned by the query to the data source. It does not make any changes or transformations with data or send data to Anodot

To create a raw pipeline use the command `agent pipeline create-raw -f path/to/config.json`

#### Properties list
Property | Required | Value type in config file | Description
---------|----------|---------------------------|------------
`source` | yes | String | Source config name
`pipeline_id` | yes | String | Unique pipeline identifier
`query` | yes | String | Query. Please always add `{TIMESTAMP_CONDITION}` constant to the where clause so the agent can make queries based on timestamp 
`interval`  | yes | Integer     | Query data every N seconds
`delay`     | no | Integer      | Seconds, Collect data with a specified delay, e.g. the pipeline will retrieve data until `now -(minus) delay`, it will not fetch the latest data immediately
`timestamp` | yes | Object | Names of columns which will be used as dimensions, columns may only be strings
`days_to_backfill` | no | Integer | Collect data starting N days ago
`max_number_of_metrics` | no | Integer | Set this field if you want to save only a certain number of records to the filesystem
`logging_of_queries_enabled` | no | Boolean | Enables logging of SQL queries into the local destination file along with data that was retrieved
`send_data_format` | no | String | Choose a data format in which the data will be saved to the filesystem. Possible values are: `JSON`, `DELIMITED`. Default: `DELIMITED`

#### Example:
```
[
  {
    "source": "mysql_raw",
    "pipeline_id": "mysql_raw",
    "interval": 300,
    "days_to_backfill": 30,
    "query": "SELECT * FROM test WHERE {TIMESTAMP_CONDITION} AND Country = 'USA'",
    "timestamp": {
      "type": "unix_ms",
      "name": "timestamp_unix_ms"
    },
    "send_data_format": "JSON"
  }
]
```


### Transformation scripts and dynamic tags

All JDBC pipelines that use schema support custom transformation scripts, they can be specified under the `transform_script` key in the pipeline configuration and they must use JavaScript. This script is applied to the raw data before it's transformed into Anodot metrics. To manipulate the data you need to iterate over the `records` object that is accessible in the transform script.

Also, JDBC schema pipelines have the `__tags` internal variable in the JavaScript transformation stage, the pipeline checks if this variable contains any data and if yes, it adds this data to the current metric `tags` field.

Using these two features we can implement dynamic tags addition. Imagine the data we extracted from a storage has the column `tags` that contains a string of tags in the format: `('tag1','value1') ('tag2','value2')`
Here is an example how we can add those tags to Anodot metrics:
```
// iterate over all data records and contain raw data
for (var i = 0; i < records.length; i++) {
    // split a string of tags by space to have an array of pairs in brackets, now it contains ["('tag1','value1')", "('tag2','value2')"]
    var tags_strings = record.value['tags'].split(" ")
    for (var j = 0; j < tags_strings.length; j++) {        
        if (records[i].value['__tags'] === null) {
            records[i].value['__tags'] = {}
        }

        // define a regex to extract tags from strings and apply it to every string
        var r = /\(\'([^']+)\'[^']+\'([^']+)\'/g
        var res = r.exec(tags_strings[j];

        tag = res[1]
        val = res[2]

        // add the tag and the value to the __tags dictionary that later will be added to the Anodot metric tags 
        records[i].value['__tags'][tag] = [val]
    }
}
```

The resulting metric will contain:
```
"tags": {
  "tag1": ["val1"],
  "tag2": ["val2"]
}
```