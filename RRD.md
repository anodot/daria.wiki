The RRD integration reads data from RRD files that can be provided in a directory or in an archive. Please make sure that these files are updated with the same interval as specified in the pipeline configuration, otherwise, the data might be missing.

### Source file config

Property | Type | Description
---------|------|------------
`type` | String | Specify source type. Value - `cacti`
`name` | String | Unique source name
`config` | Object | Source configuration

All properties are required

#### `config` object properties:
Property | Type | Required | Description |
---------|------|----------|-------------|
`rrd_archive_path`    | String | No | Either `rrd_archive_path` or `rrd_dir_path` key must be specified
`rrd_dir_path`        | String | No | Either `rrd_archive_path` or `rrd_dir_path` key must be specified
`archive_compression` | String | No | If RRD files are provided in the archive specify the archive compression type: gz, bz2, xz



File config example:
```json
[
{
    "type": "rrd",
    "name": "rrd_dir",
    "config": {
      "rrd_dir_path": "/home/user/rrd/"
    }
  },
  {
    "type": "rrd",
    "name": "rrd_archive",
    "config": {
      "rrd_archive_path": "/home/user/cacti_rrd.tar.gz",
      "archive_compression": "gz"
    }
  }
]
```

### Pipeline File config

#### Properties list
Property | Type | Required | Description
---------|------|----------|------------
`source` | String | Yes | 
`pipeline_id` | String | Yes |
`step` | Integer | Yes | Step that is used in RRD files. If not specified, `interval` will be used as a step
`interval` | Integer | Yes | How often to read the data from rrd files, unit - seconds
`days_to_backfill` | Integer | No
`delay` | Integer | No | Amount of time to wait before fetching data, units - minutes
`properties` | Object | No |
`Tags` | Object | No |
`convert_bytes_into_bits` | Boolean | No |
`dynamic_step` | Boolean | No | If this is set to true, the pipeline will take data with the lowest step that is available for RRD files
 `notifications` | Object | No | See [notifications](https://github.com/anodot/daria/wiki/Notification-configuration) page

#### Example

```json
[{
    "source": "rrd_archive",
    "pipeline_id": "rrd_archive",
    "interval": 3600,
    "delay": 3,
    "dynamic_step": true,
    "days_to_backfill": 7
}]
```