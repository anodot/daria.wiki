`agent apply` command automatically creates or updates sources and pipelines using .json files that contain pipeline and source configs.

In order to use this script you need to:
1. Create the main directory (with any name) and `sources` and `pipelines` subdirectories anywhere on your system. `sources` and `pipelines` directories can have any number of subdirectories, the script will recursively walk through all of them and try to create sources and pipelines using configs found in there.
2. Put your .json files with source and pipeline configs to the corresponding directories
3. Copy this directory to the container to any location (for example to /opt)

After doing these steps use the command and specify the directory inside the container where you put the files

### Example

```
cd /opt/agent/
mkdir sources
mkdir pipelines
...
docker cp /opt/agent anodot-agent:/opt
docker exec anodot-agent agent apply -d /opt/agent
```
