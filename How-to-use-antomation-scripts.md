The script `populate_sources_and_pipelines.py` (usually it's located in the `/usr/src/app/src/agent/scripts/antomation/` directory) automatically creates or updates sources and pipelines using config files that are located in `sources` and `pipelines` directories.

In order to use this script you need to:
1. Create a main directory with `sources` and `pipelines` subdirectories anywhere on your system
2. Provide write access to it for the script
3. Set absolute path to the created directory in the `ANTOMATION_WORKDIR` environment variable
4. Put your .json files with source and pipeline configs to the corresponding directories

After doing these steps you can run the script.

`sources` and `pipelines` directories can have any number of subdirectories, the script will recursively walk through all of them and try to create sources and pipelines using configs found in there.

When you run the script for the first time, it will create `checksums` directory in the `ANTOMATION_WORKDIR` where checksums of all files will be saved. Thus, when you run the script multiple times, only sources and pipelines, whose configs changed, will be updated
