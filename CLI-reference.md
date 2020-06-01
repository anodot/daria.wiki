* [Destination](#destination)
* [Source](#source)
    * [Create source](#1-create-source)
    * [Edit source](2-edit-source)
    * [List all sources](#3-list-all-sources)
    * [Delete source](#4-delete-source)
* [Pipeline](#pipeline)
    * [Create pipeline](#1-create-pipeline)
    * [Edit pipeline](#2-edit-pipeline)
    * [List all pipelines](#3-list-all-pipelines)
    * [Delete pipeline](#4-delete-pipeline)
    * [Pipeline info](#5-pipeline-info)
    * [Pipeline logs](#6-pipeline-logs)
    * [Reset pipeline offset](#7-reset-pipeline-offset)
    * [Start pipeline](#8-start-pipeline)
    * [Stop pipeline](#9-stop-pipeline)
    * [Force stop pipeline](#10-force-stop-pipeline)
    * [Destination logs](#11-destination-logs)
* [Update](#update)


## Destination

### 1. Data destination config.
*Anodot API token* - You can copy it from Settings > API tokens > Data Collection in your Anodot account.
Also here you can configure proxy for connecting to Anodot. For directory pipelines you need also to use api key [Instructions](https://support.anodot.com/hc/en-us/articles/360002631114-Token-Management-#AccessKeys)

```
agent destination
```
Example:

```
> agent destination
Anodot data collection token: tokenhere
Use proxy for connecting to Anodot? [y/N]: y
Proxy uri: http://squid:3181
Proxy username []:
Proxy password []:
Anodot access key []: apikey
Destination configured
```


**Options**:
- `-t`, `--token` TEXT
- `--proxy` / `--no-proxy`
- `--proxy-host` TEXT
- `--proxy-user` TEXT
- `--proxy-password` TEXT

## Source

Data sources management. Available types: `mongo`, `kafka`, `influx`


### 1. Create source
```
agent source create [OPTIONS]
```
**Options**:
- `-a, --advanced`
- `-f, --file FILENAME` - path to config file


### 2. Edit source
```
agent source edit [OPTIONS] NAME
```
**Options**:
- `-a, --advanced`
- `-f, --file FILENAME` - path to config file

**Arguments**: `NAME` - source name, required argument


### 3. List all sources
```
agent source list
```


### 4. Delete source
```
agent source delete NAME
```

**Arguments**: `NAME` - source name, required argument


***


## Pipeline
Pipelines management

### 1. Create pipeline
```
agent pipeline create [OPTIONS]
```
**Options**:
- `-a, --advanced`
- `-f, --file FILENAME` - path to config file


### 2. Edit pipeline
```
agent pipeline edit [OPTIONS] PIPELINE_ID
```
**Options**:
- `-a, --advanced`
- `-f, --file FILENAME` - path to config file

**Arguments**: `PIPELINE_ID ` - pipeline id, required argument


### 3. List all pipelines
```
agent pipeline list
```


### 4. Delete pipeline
```
agent pipeline delete PIPELINE_ID
```
**Arguments**: `PIPELINE_ID ` - pipeline id, required argument


### 5. Pipeline info
Show pipeline status, errors if any, statistics about amount of records sent
```
agent pipeline info [OPTIONS] PIPELINE_ID
```
**Options**: `-l, --lines INTEGER`

**Arguments**: `PIPELINE_ID ` - pipeline id, required argument


### 6. Pipeline logs
```
agent pipeline logs [OPTIONS] PIPELINE_ID
```
**Options**:
- `-l, --lines INTEGER`
- `-s, --severity [INFO|ERROR]`

**Arguments**: `PIPELINE_ID ` - pipeline id, required argument


### 7. Reset pipeline offset
```
agent pipeline reset PIPELINE_ID
```
**Arguments**: `PIPELINE_ID ` - pipeline id, required argument


### 8. Start pipeline
```
agent pipeline start PIPELINE_ID
```
**Arguments**: `PIPELINE_ID ` - pipeline id, required argument


### 9. Stop pipeline
```
agent pipeline stop PIPELINE_ID
```
**Arguments**: `PIPELINE_ID ` - pipeline id, required argument


### 10. Force stop pipeline
A pipeline can be force stopped only if it is in the STOPPING state

```
agent pipeline force-stop PIPELINE_ID
```
**Arguments**: `PIPELINE_ID ` - pipeline id, required argument


### 11. Destination logs

Enable destination response logs for a pipeline (for debugging purposes
  only)
```
agent pipeline destination-logs [OPTIONS] PIPELINE_ID
```

**Options**:
- `--enable / --disable`


## Update
Run this command after updating the images. It recreates all pipelines to apply changes
```
agent update
```