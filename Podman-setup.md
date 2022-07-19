### Prerequisites
- Podman & podman-compose. [Podman installation guide](https://podman.io/getting-started/installation), [podman-compose installation guide](https://github.com/containers/podman-compose#Installation)
- Add registry
```bash
# vim ~/.config/containers/registries.conf

[registries.search]
registries = ['docker.io']
```

* [Install from script](#install-from-script)
* [Install from Docker images](#install-from-docker-images)


### Install from script
1. Download [agent.zip](files/agent.zip)
2. Run `unzip agent.zip`
3. Run `podman-compose pull` (it uses _docker-compose.yml_ by default)
4. Run `podman-compose up -d`

### Install from Docker images
1. Copy existing Docker images to Podman
```bash
podman pull docker-daemon:anodot/daria:latest
podman pull docker-daemon:anodot/streamsets:latest
podman pull docker-daemon:postgres:9.6.19
```
2.
