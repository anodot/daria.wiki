This collector can read files from a directory. Files must be present on the same machine where agent is installed.

To make allow the agent to read the files you need to map the directory with container's volumes. Example:
```yaml
services:
  dc:
    image: anodot/streamsets:latest
    restart: on-failure
    volumes:
      - sdc-data:/data
      - /path/to/dir/on/the/host:/home/dir-name
```

All files must be named `<date>_<text>`, for example `2020-01-01_data.csv`. 
Date should represent the last timestamp in a file. It will be sent as a watermark to push data for processing

All files must arrive to the directory strictly in chronological order.

When you create a pipeline, schema is created. All metrics you push are associated with that schema.
If you edit the pipeline and schema changes, old schema and all metrics associated with it are deleted and new schema is created

### Source config
- *Directory path* - path to the directory inside the container (in the example above it's `/home/dir-name`)
- *File name pattern* - File which names match this pattern ([GLOB](https://facelessuser.github.io/wcmatch/glob/)) the agent will read 


File config example:
```json
[
  {
    "type": "directory",
    "name": "test_dir_json",
    "config": {
      "conf.spoolDir": "/home/test-directory-collector",
      "conf.filePattern": "*.csv",
      "conf.dataFormat": "DELIMITED",
      "csv_mapping": {"0": "first_column_name", "1": "second_column_name"},
      "conf.dataFormatConfig.csvFileFormat": "CUSTOM",
      "conf.dataFormatConfig.csvCustomDelimiter": "|"
    }
  }
]
```