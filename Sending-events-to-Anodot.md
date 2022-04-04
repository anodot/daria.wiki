Agent supports a special type of pipeline, that can send events to Anodot. It's very similar to regular pipelines that send metrics, except that to create an event pipeline the command `agent pipeline create-events` is used.

First, you need to create a source (currently only `directory` sources are supported), and then create an events pipeline using the command above.

### Source configuration

Events directory source configuration is the same as regular directory source, check the [directory source configuration page](https://github.com/anodot/daria/wiki/Directory-(Files)#source-file-config).

### Pipeline configuration

#### `config` object properties:
Property       | Type    | Required | Description
---------------|---------|----------| -----------
`source`       | String  | Yes      | Name of the source the pipeline will use
`pipeline_id`  | String  | Yes      | The pipeline id
`pipeline_type`| String  | Yes      | Must be set to `events_pipeline`
`mapping`      | Object  | No       | Mapping of input fields to the fields of Anodot events

`mapping` keys:
Key           | Required | Description
--------------|----------|-------------
`title`       | _required_ | The event's title
`description` | _optional_ | A description of the event
`type`        | _optional_ | Currently it's automatically set to `SUPPRESS` so you don't need to specify it
`category`    | _required_ | The name of the pre-defined category that the event belongs to (e.g deployments, marketing_campaigns, holidays) [required]. If a relevant category does not exist, create one. To create a new category, see [create category](https://docs.anodot.com/#create-event-category)
`source`      | _optional_ | Currently it's automatically set to `Agent` so you don't need to specify it
`startDate`   | _required_ | The start time of the event. Needs to be in epochtime (seconds)
`endDate`     | _optional_ | The end time of the event. Needs to be in epochtime (seconds)
`properties`  | _optional_ | An list of fields to use as event properties

Any key of the mapping might be omitted or the whole mapping might not be specified. In that case, Agent will assume that the name of a data source field corresponds to the Anodot event parameter. For example, the `title` event parameter will be extracted from the `title` column of a CSV file that contains the event description.

Example of a configuration:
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