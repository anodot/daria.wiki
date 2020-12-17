The script `populate_sources_and_pipelines.py` (it's located in the `/usr/src/app/src/agent/scripts/antomation/` directory in the agent container) automatically creates or updates sources and pipelines using .json files that contain pipeline and source configs.

In order to use this script you need to:
1. Create a main directory (with any name) and `sources` and `pipelines` subdirectories anywhere on your system. `sources` and `pipelines` directories can have any number of subdirectories, the script will recursively walk through all of them and try to create sources and pipelines using configs found in there.
2. Put your .json files with source and pipeline configs to the corresponding directories
3. In the agent docker-compose file bind the created directory to a directory in the container (see the `volume` section in the example docker-compose file)
4. Set absolute path to the bound directory in the `ANTOMATION_WORKDIR` environment variable (see the `environment` section in the example docker-compose file)

After doing these steps you can run the script using the command

`docker exec anodot-agent python /usr/src/app/src/agent/scripts/antomation/populate_sources_and_pipelines.py`


When you run the script for the first time, it will create the `checksums` directory in the `ANTOMATION_WORKDIR` where checksums of all files will be saved. Thus, when you run the script multiple times, only sources and pipelines, whose configs changed, will be updated


### Example

```
cd /opt/agent/
mkdir antomation
cd antomation
mkdir sources
mkdir pipelines
cp /some/path/to/sources/* /opt/agent/antomation/sources/
cp /some/path/to/pipelines/* /opt/agent/antomation/pipelines/
```

Example of a configuration in a docker-compose file:
```
agent:
    # ... other settings ...
    environment:
      # ... other env variables ...
      ANTOMATION_WORKDIR: '/usr/src/app/antomation'
    volumes:
      - /opt/agent/antomation:/usr/src/app/antomation
```