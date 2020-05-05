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

### Source config
- *Directory path* - path to the directory inside the container (in the example above it's `/home/dir-name`)
- *File name pattern* - File which names match this pattern (GLOB) will read 