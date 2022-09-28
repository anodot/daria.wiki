Agent supports a special type of pipeline, that can send events to Anodot. It's very similar to regular pipelines that send metrics, except that to create an event pipeline the command `agent pipeline create-events` is used.

First, you need to create a source, and then create an events pipeline using the command above.

### Supported sources:
* `directory`
* `mysql`
* `mssql`
* `oracle`
* `postgres`
* `clickhouse`
* `databricks`
* `impala`

### Source configuration

Event source configuration is the same as regular source.
Check the configuration pages for:
* [Directory source configuration page](https://github.com/anodot/daria/wiki/Directory-(Files)#source-file-config)
* [MySQL, PostgreSQL, Clickhouse, Oracle, Databricks, MSSQL, Impala source configuration page](https://github.com/anodot/daria/wiki/MySQL,-PostgreSQL,-Clickhouse,-Oracle,-Databricks,-MSSQL,-Impala#source-file-config)
### Pipeline configuration

Property       | Type    | Required | Description
---------------|---------|----------| -----------
`source`       | String  | Yes      | Name of the source the pipeline will use
`pipeline_id`  | String  | Yes      | The pipeline id
`pipeline_type`| String  | Yes      | Must be set to `events_pipeline`
`mapping`      | Object  | No       | Mapping of input fields to the fields of Anodot events

For not `directory` pipeline, check the MySQL, PostgreSQL, Clickhouse, Oracle, Databricks, MSSQL, Impala [properties list](https://github.com/anodot/daria/wiki/MySQL,-PostgreSQL,-Clickhouse,-Oracle,-Databricks,-MSSQL,-Impala#properties-list).

`mapping` keys:
Key           | Description
--------------|-------------
`title`       | The event's title
`description` | A description of the event
`type`        | Currently it's automatically set to `SUPPRESS` so you don't need to specify it
`category`    | The name of the pre-defined category that the event belongs to (e.g deployments, marketing_campaigns, holidays) [required]. If a relevant category does not exist, create one. To create a new category, see [create category](https://docs.anodot.com/#create-event-category)
`source`      | Currently it's automatically set to `Agent` so you don't need to specify it
`startDate`   | The start time of the event. Needs to be in epochtime (seconds)
`endDate`     | The end time of the event. Needs to be in epochtime (seconds)
`properties`  | A list of CSV columns to use their values as event properties. Key - column name, value - value from a column

Any key of the mapping might be omitted or the whole mapping might not be specified. In that case, Agent will assume that the name of a data source field corresponds to the Anodot event parameter. For example, the `title` event parameter will be extracted from the `title` column of a CSV file that contains the event description.

The **required** fields that must always be present in your source data are: `title`, `category` and `startDate`

Example of a `directory` pipeline configuration:
```
{
    "source": "csv_events_directory",
    "pipeline_id": "production_events",
    "pipeline_type": "events_pipeline",
    "mapping": {
      "title": "Event name",
      "description": "Description",
      "category": "Category",
      "properties": [
        "Status",
        "Impact Type"
      ]
    }
  }
```

Example of a `mysql`, `mssql`, `oracle`, `postgres`, `clickhouse`, `databricks`, `impala` pipeline configuration:
```
  {
    "source": "mysql_source",
    "pipeline_id": "mysql_pipeline",
    "pipeline_type": "events_pipeline",
    "query": "SELECT * FROM events WHERE {TIMESTAMP_CONDITION}",
    "timestamp": {
      "type": "unix",
      "name": "startDate"
    },
    "mapping": {
      "description": "Description",
      "properties": [
        "status",
        "Impact_Type"
      ]
    },
    "interval": 86400
  }
```
`interval`, `timestamp`, `query` is required for MySQL pipeline, check other [properties](https://github.com/anodot/daria/wiki/MySQL,-PostgreSQL,-Clickhouse,-Oracle,-Databricks,-MSSQL,-Impala#properties-list) for `mysql`, `mssql`, `oracle`, `postgres`, `clickhouse`, `databricks`, `impala` pipelines.