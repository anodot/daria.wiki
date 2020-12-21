# Welcome to Anodot Daria Agent's documentation!

* [Main concepts](#main-concepts])
* [How to install](#how-to-install)
* [How to upgrade](#how-to-upgrade)
* [How to access the agent](#how-to-access-the-agent)
* [Basic flow](#basic-flow)
* [How to set up multiple instances of StreamSets](https://github.com/anodot/daria/wiki/How-to-set-up-multiple-instances-of-StreamSets)
* [Monitoring](#monitoring)
* [Troubleshooting](#troubleshooting)

## Main concepts
### Agent structure
![agent structure](https://github.com/anodot/daria/blob/master/docs/img/system_description.svg)

### Config structure
- **Source** - This is where you want your data to be pulled from. Available sources: `mongo`, `kafka`, `influx`, `mysql`, `postgres`
- **Destination** - Where to put your data. Available destinations: *http client* - Anodot rest API endpoint
- **Pipeline** - pipelines connect sources and destinations with data processing and transformation stages

![CLI config structure](https://github.com/anodot/daria/blob/master/docs/img/CLI_config_structure.svg)

#### What pipelines do:

1. Take data from source
2. If destination is http client - every record is transformed to json object according to specs of anodot 2.0 metric protocol
3. Values are converted to floating point numbers
4. Timestamps are converted to UNIX timestamp in seconds


## Available integrations
- Directory (Files) - `directory`
- Elasticsearch - `elastic`
- InfluxDB - `influx`
- Kafka - `kafka`
- MongoDB - `mongo`
- MySQL - `mysql`
- PostgreSQL - `postgres`
- Sage - `sage`
- Splunk - `splunk`
- VictoriaMetrics - `victoria`

## Required machine resources
Standard requirement: 8vCPU 12 RAM

## How to install
#### Prerequisites
- Docker & docker-compose. [Docker installation guide](https://docs.docker.com/install/), [docker-compose installation guide](https://docs.docker.com/compose/install)
- An active Anodot account; the data destination.

_Note: if you're going to work with the agent using REST API, you need to forward the 80 port from the agent docker container to your host machine. To do that uncomment the `ports` paragraph in the docker-compose.yaml file for the agent service (either taken from the [Install using docker compose](https://github.com/anodot/daria/wiki#install-using-docker-compose) section or downloaded as a part of the agent.zip archive from [Install using the shell script](https://github.com/anodot/daria/wiki#install-using-the-shell-script)). You can change the target port form 8080 to any other port if needed_

### Install using the shell script
1. Download [agent.zip](https://github.com/anodot/daria/files/5458133/agent.zip)
2. Run `unzip agent.zip`
3. Run `./agent.sh install`

### Install using `docker-compose`
1. Here is the example of docker-compose config. Save it at as `docker-compose.yaml` to the destination folder:
```yaml
version: '3.1'

services:
  dc:
    image: anodot/streamsets:latest
    restart: on-failure
    container_name: anodot-sdc
    environment:
      SDC_JAVA_OPTS: "${SDC_JAVA_OPTS} -Xmx4096m -Xms4096m -server"
    volumes:
      - sdc-data:/data

  agent:
    image: anodot/daria:latest
    container_name: anodot-agent
    hostname: agent
    restart: always
    environment:
      STREAMSETS_URL: 'http://dc:18630'
    stdin_open: true
    tty: true
    depends_on:
      - dc
    ports:
      - 8080:80
    volumes:
      - sdc-data:/sdc-data

  db:
    image: postgres
    restart: always
    environment:
      POSTGRES_USER: agent
      POSTGRES_PASSWORD: agent
      POSTGRES_DB: agent
    volumes:
      - /var/lib/postgresql/data

volumes:
  sdc-data:
  agent-data:
```
Increase Java heap size in `SDC_JAVA_OPTS` if you plan to run a lot of pipelines.

Make sure to provide persistent volumes to the agent. Persistent volumes will be used to recover from the server restart and resume pipeline work from the last offset.

[Installation via kubernetes](https://github.com/anodot/daria/wiki/Kubernetes-setup)

To disable sources validation and data preview use environmental variable `VALIDATION_ENABLED`

3. From the destination folder run:
```
docker-compose up -d
```

## How to access the agent

### Script installation

```
./agent.sh run
```

### Docker Compose installation

Attach to docker container with the agent and run database migrations

```
docker exec -it anodot-agent bash
alembic upgrade head
```

### Kubernetes installation

```shell script
kubectl exec -it streamsets-agent-0 -c agent bash
alembic upgrade head
```

Where `streamsets-agent-0` should be replaced with the actual pod name

## How to upgrade
To upgrade to the latest docker images you need to stop and remove current containers, pull new images and create new containers.
All pipelines will be automatically restarted after containers are recreated.

### Breaking compatibility
- When upgrading from a version `>2.0.1`:
    - Run `docker exec -i anodot-agent alembic upgrade head`
    - Run `docker exec -i anodot-agent python src/agent/scripts/upgrade/3.0.0-create_default_streamsets.py`
    - Run `docker exec -i anodot-agent agent pipeline update`
- When upgrading from a version `<2.0.0`:
    - Upgrade to the 1.18.1 first
    - Install a postgres database alongside the agent (refer to the docker-compose or kubernetes installation instructions)
    - Run `docker exec -i anodot-agent alembic upgrade head`
    - Run `docker exec -i anodot-agent python src/agent/scripts/migrate-to-db.py`
    - Run `docker exec -i anodot-agent python src/agent/scripts/upgrade/3.0.0-create_default_streamsets.py`
    - Run `docker exec -i anodot-agent agent pipeline update`
- If you upgrade from a version `<1.15.0` execute `agent destination` command before running `agent update`
- If you upgrade from a version `<1.6.0` kafka pipelines will be deprecated. They will still be running but you won't be able to update them.
You will need to delete pipelines, delete sources and recreate them with the new config according to the documentation

### Script installation
```
./agent.sh upgrade
agent pipeline update
```

### Docker Compose installation
Execute the following commands in the directory where your `docker-compose.yml` lies:
```bash
docker-compose pull
docker-compose up -d
docker exec -it anodot-agent bash
alembic upgrade head
agent pipeline update
```

### Kubernetes installation
1. Set version tag for **both** images
2. Apply kubernetes config
3. Attach to the agent container
4. Run
```bash
alembic upgrade head
agent pipeline update
```

### Basic flow

1. Add a streamsets instance
```
root@agent:/usr/src/app# agent streamsets add
Enter streamsets url: http://dc:18630
Username [admin]: 
Password [admin]: 
Agent external URL [http://anodot-agent]: 
```

2. Create a destination.

```
> agent destination
Use proxy for connecting to Anodot? [y/N]: y
Proxy uri: http://squid:3181
Proxy username []:
Proxy password []:
Destination url [https://api.anodot.com]: https://api.anodot.com
Anodot data collection token: tokenhere
Anodot access key: apikey
Destination configured
```
You can connect to Anodot application using a proxy. To do that, specify proxy uri, username and password.

Destination url is a url of an Anodot application where all data will be transferred.

To get Anodot data collection token, open your Anodot account, go to Settings > API tokens > Data Collection > Copy.

Add Anodot access key. Please follow the [instructions](https://support.anodot.com/hc/en-us/articles/360002631114-Token-Management-#AccessKeys) to get it.

After the destination is created you can check the Monitoring pipeline is running and monitoring data is being passed to Anodot

3. Create a source

```
agent source create
```

4. Create a pipeline

```
agent pipeline create
```

5. Run the pipeline

```
agent pipeline start PIPELINE_ID
```

6. Check pipeline status

```
agent pipeline info PIPELINE_ID
```

7. If errors occur - check the troubleshooting section
    1. Fix errors
    2. Stop the pipeline `agent pipeline stop PIPELINE_ID`
    3. Reset pipeline origin `agent pipeline reset PIPELINE_ID`
    4. Run pipeline again



## Monitoring
When you create a destination, monitoring pipeline inside the agent is created. It pushes to Anodot some system metrics such as:
* cpu_load
* live_threads
* heap_memory_usage
* non_heap_memory_usage
* ConcurrentMarkSweep_collections
* ConcurrentMarkSweep_time
* ParNew_collections
* ParNew_time
* health_check - every 60 seconds monitoring pipeline must send health check with value 1 to indicate that it’s working (normal value is 4-5 every 5 minutes)
* destination_latency - how long the request to Anodot API is executed

Metrics for each pipeline:
* pipeline_batchCount
* pipeline_batchErrorRecords
* pipeline_batchInputRecords
* pipeline_batchOutputRecords

Dimensions: 
* source: agent_monitoring
* host_id - randomly generated string for each container
* pipeline_id - for pipeline metrics
* pipeline_type - for pipeline metrics

Tags:
* host_name - `HOSTNAME` environmental variable

You can also import prebuilt [monitoring dashboard](https://raw.githubusercontent.com/anodot/daria/master/docs/dashboard.json) 

Total amount of metrics generated by monitoring: number of agents * 10 + number of pipelines * 5

Suggested alerts:
* Health check value is less than 3 (time scale 5 min) 
* Memory usage and CPU usage based on your machine capacity

## Troubleshooting

Pipelines may not work as expected for several reasons, for example, wrong configuration,
or some issues connecting to the destination, etc. You can look for errors in three locations:

1. `agent pipeline info PIPELINE_ID` - This command will show some issues if a pipeline is misconfigured

2. `agent pipeline logs -s ERROR PIPELINE_ID` - shows error logs if any

3. Also sometimes records may not reach the destination because errors happened in one of data processing and transformation stages. To see these errors use this command: 

```bash
get_errors PIPELINE_ID
```

4. It's possible to enable logging of requests to Anodot and see the exact data being sent.
    1. Stop the pipeline `agent pipeline stop PIPELINE_ID`
    2. Enable logging `agent pipeline destination-logs --enable PIPELINE_ID`
    3. Start the pipeline `agent pipeline start PIPELINE_ID`
    4. See logs `destination_logs`
    5. After troubleshooting stop the pipeline and disable logs because they consume a lot of space `agent pipeline destination-logs --disable PIPELINE_ID`
    
    
