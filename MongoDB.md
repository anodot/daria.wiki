Supported versions: MongoDB 3.0+


### Source config

- *Connection string* - database connection string e.g. `mongodb://mongo:27017`
- *Username*
- *Password*
- *Authentication Source* - for delegated authentication, specify alternate database name. Leave blank for normal authentication
- *Database*
- *Collection*
- *Offset type* - `OBJECTID`, `STRING` or `DATE`. Default - `OBJECTID`
- *Initial offset* - Number of days ago or specific date (format `YYYY-MM-DD HH:mm:ss`) when to start pulling data from (default 3 days ago). 
- *Offset field* - default `_id`
- *Batch size* - how many records to send to further pipeline stages. Default - 1000 records
- *Max batch wait time (seconds)* - how many time to wait until batch will reach it's size. Default - 5 seconds

#### Example:

```
> agent source create
Choose source (mongo, kafka, influx): mongo
Enter unique name for this source config: mongo_test
Connection string: mongodb://mongo:27017
Username []:
Password []:
Authentication Source []:
Database: test
Collection: transactions
Is collection capped [False]:
Initial offset: 0
Offset type (OBJECTID, STRING, DATE) [OBJECTID]:
Offset field [_id]:
Batch size [1000]:
Max batch wait time (seconds) [5]:
Source config created
```

### Source file config

Property | Type | Description
---------|------|------------
`type` | String | Specify source type. Value - `influx`
`name` | String | Unique source name - also the config file name
`config` | Object | Source configuration

All properties are required

#### `config` object properties:
Property | Type | Required | Description
---------|------|----------| -----------
configBean.mongoConfig.connectionString | String | yes | database connection string e.g. `mongodb://mongo:27017`
configBean.mongoConfig.username | String | no | username
configBean.mongoConfig.password | String | no | password
configBean.mongoConfig.authSource | String | no | for delegated authentication, specify alternate database name. Leave blank for normal authentication
configBean.mongoConfig.database | String | yes | database
configBean.mongoConfig.collection | String | yes | Collection
configBean.offsetType | String | no | `OBJECTID`, `STRING` or `DATE`. Default - `OBJECTID`
configBean.initialOffset | String | no | Amount of days ago or specific date (format YYYY-MM-DD HH:mm:ss) when to start pulling data from (default 3 days ago)
configBean.offsetField | String | no | default `_id`
configBean.batchSize | String | no | how many records to send to further pipeline stages. Default - 1000 records
configBean.maxBatchWaitTime | String | no | how many time to wait until batch will reach it's size. Default - 5 seconds

**Example**
```json
[
  {
    "type": "mongo",
    "name": "test_mongo_1",
    "config": {
      "configBean.mongoConfig.connectionString": "mongodb://mongo:27017",
      "configBean.mongoConfig.database": "test",
      "configBean.mongoConfig.collection": "adtech",
      "configBean.mongoConfig.username": "root",
      "configBean.mongoConfig.password": "root",
      "configBean.mongoConfig.authSource": "admin"
    }
  }
]
```

### Pipeline config

- *Pipeline ID* - unique pipeline identifier (use human-readable name so you could easily use it further)
- *Measurement name* - what do you measure (this will be the value of `what` property in anodot 2.0 metric protocol)
- Measurement values config
    - Basic
        - *Value* - enter property name
    - Advanced
        - *Value type* - property (if measurement value is one of data properties) or constant (if measurement value is constant for every record, for example when you measure is records count, so for every record measurement value equals 1)
        - *Value* - if type property - enter property name, if type constant - enter value
- *Target type* - represents how samples of the same metric are aggregated in Anodot. Valid values are: `gauge` (average aggregation), `counter` (sum aggregation). Default - `gauge`
- *Timestamp property name*
- *Timestamp property type* - default :code:`unix`
    - `string` (must specify format)
    - `datetime` (if property has database specific datetime type like `Date` in mongo)
    - `unix_ms` (unix timestamp in milliseconds)
    - `unix` (unix timestamp in seconds)
- *Timestamp format string* - if timestamp property type is string - specify format according to this [spec](https://docs.oracle.com/javase/8/docs/api/java/text/SimpleDateFormat.html).
- *Required dimensions* - Names of properties delimited with spaces. If these fields are missing in a record, it goes to error stage
- *Optional dimensions* - Names of properties delimited with spaces. These fields may be missing in a record
- (Advanced) Additional properties - additional properties with static values to pass to Anodot as dimensions. Format - key1:value1 key2:value2 key3:value3
- (Advanced) Tags. Format - key1:value1 key2:value2 key3:value3

If your JSON data has nested structure you can specify path to required field with `/` sign. For example:

```json
    {
      "amount": 100,
      "transaction": {
        "type": "SALE",
        "status": "SUCCESS"
      }
    }
```

To specify these fields in pipeline config you can type `transaction/type` and `transaction/status`


#### Example:

```
> agent pipeline create
Choose source config (mongo_test): mongo_test
Choose destination (http) [http]:
Pipeline ID (must be unique): test
Measurement name: transactions_amount
Value property name: amount
Target type (counter, gauge) [gauge]:
Timestamp property name: time
Timestamp property type (string, datetime, unix, unix_ms) [unix]:
Required dimensions [[]]: transaction/type transaction/status
Optional dimensions [[]]:
Created pipeline test
>
> agent pipeline create -a
Choose source config (mongo_test): mongo_test
Choose destination (http) [http]:
Pipeline ID (must be unique): test
Measurement name: transactions_count
Value (property name or constant value): 1
Value type (property, constant): constant
Target type (counter, gauge) [gauge]: counter
Timestamp property name: time
Timestamp property type (string, datetime, unix, unix_ms) [unix]: string
Timestamp format string: yyyy-MM-dd'T'HH:mm:ss.SSSZ
Required dimensions [[]]: transaction/type transaction/status
Optional dimensions [[]]:
Additional properties []: key1:value1 key2:value2 key3:value3
Tags []: key1:value1 key2:value2 key3:value3
Created pipeline test
```

### Pipeline File config

#### Properties list
Property | Required | Property name in config file | Value type in config file | Description
---------|----------|------------------------------|---------------------------|------------
*Source* | yes | source | String | Source config name
*Pipeline ID* | yes | `pipeline_id` | String | Unique pipeline identifier (use human-readable name so you could easily use it further)
*Measurement name* | yes | `measurement_name` | String | what do you measure (this will be the value of :code:`what` property in anodot 2.0 metric protocol)
*Value* | yes | `value` | Object | Value object
*Target type* | no | `target_type` | String | represents how samples of the same metric are aggregated in Anodot. Valid values are: `gauge` (average aggregation), `counter` (sum aggregation)
*Dimensions* | yes | `dimensions` | Object | Dimensions object
*Timestamp* | no | `timestamp` | Object | Timestamp object. When not specified kafka timestamp is used
*Additional properties* | no | `properties` | Object with key-value pairs | Additional properties with static values to pass to Anodot as dimensions.

When editing pipelines only `pipeline_id` is required.

#### `Value` object properties:
Property | Type | Description
---------|------|------------
`type` | String | `property` or `constant`
`value` | String | property name or constant value

All properties are required

#### `Timestamp` object properties:
Property | Type | Description
---------|------|------------
`type` | String | `string`, `datetime`, `unix` or `unix_ms`
`name` | String | Property name
`format` | String | Specify format if timestamp type is string

Required properties are `type` and `name`

#### `Dimensions` object properties:
Property | Type | Description
---------|------|------------
`required` | List of strings | These properties are always present in a record
`optional` | List of strings | These properties may be missing in a record

All properties are required

#### Example

```json
[
  {
    "source": "test_mongo",
    "pipeline_id": "test_mongo_file_short",
    "measurement_name": "clicks",
    "value": "Clicks",
    "dimensions": ["ver", "Country"],
    "timestamp": {
      "type": "unix_ms",
      "name": "timestamp_unix_ms"
    }
  },
  {
    "source": "test_mongo",
    "pipeline_id": "test_mongo_file_full",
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