* [Topology sources](#topology-sources)
* [Pipeline config](#pipeline-file-config)
* [Configuration of dimensions, measurements and tags](#configuration-of-dimensions-measurements-and-tags)
* [Transformation functions](#transformation-functions)
* [Lookup transformations](#lookup-transformations)

Topology pipelines are used to send data to Anodot topology API, one pipeline sends one topology entity. To create a topology pipeline run the command `agent pipeline create-topology -f path/to/topology.json`.

`NOTICE: To be able to use topology pipelines a topology user must be created for your Anodot account. To learn how to create a topology user see the [docs](https://docs.anodot.com/#topology-user)`

### Topology sources
Topology pipelines use regular agent data sources, so create a source and specify its name in the topology configuration. Currently, only `directory` data source that reads CSV files is supported.

### Pipeline File config
Property | Required | Value type in config file | Description
---------|----------|---------------------------|------------
`source`      | yes | String   | Source config name
`pipeline_id` | yes | String   | Unique pipeline identifier
`interval`    | yes | Integer  | Query data every N seconds
`entity`      | yes | Object | Configuration of the topology entity

`entity` - is an object, where a key is a topology entity type and a value is entity configuration. Available topology entities are: `region`, `site`, `node`, `cell`, `card`, `interface`, `link`, `service`, `application` and `logical_group`.

Entity config is an object where a key is a field name and a value is field configuration.

#### Pipeline configuration example
```
[

]
```