# Welcome to Anodot Daria Agent's documentation!

* [Main concepts](#main-concepts)
* [How to install](#how-to-install)
* [How to upgrade](#how-to-upgrade)
* [How to access the agent](#how-to-access-the-agent)
* [Basic flow](#basic-flow)
* [How to set up multiple instances of StreamSets](https://github.com/anodot/daria/wiki/How-to-set-up-multiple-instances-of-StreamSets)
* [Monitoring](https://github.com/anodot/daria/wiki/Monitoring)
* [Troubleshooting](#troubleshooting)

## Main concepts
### Agent structure
![agent structure](https://github.com/anodot/daria/blob/master/docs/img/system_description.svg)

- **Source** - This is where you want your data to be pulled from.
- **Destination** - Where to put your data. Available destinations: *HTTP client* - Anodot rest API endpoint
- **Pipeline** - pipelines connect sources and destinations with data processing and transformation stages.
- **Raw pipeline** - are pipelines that pull data from a data source and save it to your local filesystem without any transformations. Desired output directory might be configured via the `LOCAL_DESTINATION_OUTPUT_DIR` environment variable in the agent docker container, by default it's `/usr/src/app/local-output`.

![CLI config structure](https://github.com/anodot/daria/blob/master/docs/img/CLI_config_structure.svg)

#### What pipelines do:

1. Take data from a source
2. If a destination is an HTTP client - every record is transformed to JSON object according to specs of Anodot 2.0 metric protocol
3. Values are converted to floating-point numbers
4. Timestamps are converted to UNIX timestamp in seconds


## Available integrations
- Cacti - `cacti`
- Clickhouse - `clickhouse`
- Directory (Files) - `directory`
- Elasticsearch - `elastic`
- InfluxDB - `influx`
- Kafka - `kafka`
- MongoDB - `mongo`
- MySQL - `mysql`
- PostgreSQL - `postgres`
- Sage - `sage`
- Solarwinds - `solarwinds`
- Splunk - `splunk`
- VictoriaMetrics - `victoria`
- Coralogix - `coralogix`
- Zabbix - `zabbix`

## Required machine resources
Standard requirement: 8vCPU 12 RAM

## How to install
#### Prerequisites
- Docker & docker-compose. [Docker installation guide](https://docs.docker.com/install/), [docker-compose installation guide](https://docs.docker.com/compose/install)
- An active Anodot account; the data destination.

_Note: if you're going to work with the agent using REST API, you need to forward the 80 port from the agent docker container to your host machine. To do that uncomment the `ports` paragraph in the docker-compose.yaml file for the agent service (either taken from the [Install using docker compose](https://github.com/anodot/daria/wiki#install-using-docker-compose) section or downloaded as a part of the agent.zip archive from [Install using the shell script](https://github.com/anodot/daria/wiki#install-using-the-shell-script)). You can change the target port from 8080 to any other port if needed_

### Install using the shell script
1. Download [agent.zip](files/agent.zip)
2. Run `unzip agent.zip`
3. Run `./agent.sh install`

### Install using `docker-compose`
1. Here is an example of the docker-compose config. Save it as `docker-compose.yaml` to the destination folder:
```yaml
version: '3.1'

services:
  dc:
    image: anodot/streamsets:latest
    restart: on-failure
    container_name: anodot-sdc
    environment:
      SDC_JAVA_OPTS: "${SDC_JAVA_OPTS} -Xmx8096m -Xms8096m -server"
    volumes:
      - sdc-data:/data

  agent:
    image: anodot/daria:latest
    container_name: anodot-agent
    hostname: agent
    restart: always
    environment:
      LISTEN_PORT: 8080
      AGENT_DB_HOST: 'db'
      AGENT_DB_USER: 'agent'
      AGENT_DB_PASSWORD: 'agent'
    stdin_open: true
    tty: true
    depends_on:
      - dc
      - db
    ports:
      - 8080:8080
    volumes:
      - sdc-data:/sdc-data

  db:
    image: postgres:9.6.19
    restart: always
    environment:
      POSTGRES_USER: agent
      POSTGRES_PASSWORD: agent
      POSTGRES_DB: agent
    volumes:
      - agent-data:/var/lib/postgresql/data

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

```
docker exec -it anodot-agent bash
```

### Kubernetes installation

```shell script
kubectl exec -it streamsets-agent-0 -c agent bash
```

Where `streamsets-agent-0` should be replaced with the actual pod name

## How to upgrade
### Breaking compatibility
- When upgrading to version >=3.14.0:
    The user in the agent container was changed from `root` to `agent`. It no longer allows processes to run on port 80, so we need to change the listening port for the agent API
    - Add environmental variable `LISTEN_PORT: 8080` to the agent container. (a docker-compose example is in the installation section)
    - For all StreamSets do `agent streamsets edit STREAMSETS_URL` and for the agent URL change the port to 8080. (this will cause all pipelines to be updated)
- When upgrading from a version `>2.0.1`:
    - Sequentially run scripts from `src/agent/scripts/upgrade/` directory using the command `docker exec -i anodot-agent python src/agent/scripts/upgrade/<script_name>` (don't run scripts which version is less or equal your current agent version)
    - Run `docker exec -i anodot-agent agent pipeline update`
- When upgrading from a version `<2.0.0`:
    - Upgrade to the 1.18.1 first
    - Install a Postgres database alongside the agent (refer to the docker-compose or Kubernetes installation instructions)
    - Run `docker exec -i anodot-agent python src/agent/scripts/migrate-to-db.py`
    - Sequentially run scripts from `src/agent/scripts/upgrade/` directory using the command `docker exec -i anodot-agent python src/agent/scripts/upgrade/<script_name>` (don't run scripts which version is less or equal your current agent version)
    - Run `docker exec -i anodot-agent agent pipeline update`
- If you upgrade from a version `<1.15.0` execute `agent destination` command before running `agent update`
- If you upgrade from a version `<1.6.0` Kafka pipelines will be deprecated. They will still be running but you won't be able to update them.
You will need to delete pipelines, delete sources and recreate them with the new config according to the documentation

**In order to upgrade the agent you should make such steps depending on the way the agent was installed:**

### Script installation
```
./agent.sh upgrade
```

### Docker Compose installation
If you used a specific version in the `docker-compose.yml` file instead of the `latest` for `dc` and `agent` services you should first set the desired version for them.
Execute the following commands in the directory where the `docker-compose.yml` is located:
```bash
docker-compose pull
docker-compose up -d
docker exec -i anodot-agent agent pipeline update
```

### Kubernetes installation
1. Set version tag for **both** images
2. Apply Kubernetes config
3. Attach to the agent container
4. Run
```bash
agent pipeline update
```

## Basic flow

1. Add a StreamSets instance
```
root@agent:/usr/src/app# agent streamsets add
Enter streamsets url: http://dc:18630
Username [admin]: 
Password [admin]: 
Agent external URL [http://anodot-agent]: http://anodot-agent:8080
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
You can connect to the Anodot application using a proxy. To do that, specify proxy URI, username and password.

Destination URL is a URL of an Anodot application where all data will be transferred.

To get an Anodot data collection token, open your Anodot account, go to Settings > API tokens > Data Collection > Copy.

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
    

## Troubleshooting

Pipelines may not work as expected for several reasons, for example, because of a wrong configuration,
or some issues connecting to the destination, etc. You can check for errors in such places:

1. `agent pipeline info PIPELINE_ID` - This command will show some issues if a pipeline is misconfigured

2. `agent pipeline logs -s ERROR PIPELINE_ID` - shows error logs if there are any

3. 
```
docker logs anodot-sdc
docker logs anodot-agent
docker exec -i anodot-agent cat /var/log/agent.log
```

4. It's possible to enable logging of requests to Anodot and see the exact data being sent.
    1. Stop the pipeline `agent pipeline stop PIPELINE_ID`
    2. Enable logging `agent pipeline destination-logs --enable PIPELINE_ID`
    3. Start the pipeline `agent pipeline start PIPELINE_ID`
    4. See logs `destination_logs`
    5. After troubleshooting stop the pipeline and disable logs because they consume a lot of space `agent pipeline destination-logs --disable PIPELINE_ID`
    

### Frequently asked questions
#### Can I edit a pipeline name? 
No, you need to delete the pipeline and create a new one with a new name
    
