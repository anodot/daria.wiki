### Prerequisites
- Podman & podman-compose. [Podman installation guide](https://podman.io/getting-started/installation), [podman-compose installation guide](https://github.com/containers/podman-compose#Installation)
- Add registry
```bash
# vim ~/.config/containers/registries.conf

[registries.search]
registries = ['docker.io']
```

* [Deploy from script](#deploy-from-script)
* [Deploy from Docker images](#deploy-from-docker-images)


### Deploy from script
1. Download [agent.zip](files/agent.zip)
2. Run `unzip agent.zip`
3. Run `podman-compose pull` (compose file could be named as _compose.yaml_, _docker-compose.yml_ or _container-compose.yml_ by default)
4. Run `podman-compose up -d`

### Deploy from Docker images
1. Copy existing Docker images to Podman
```bash
podman pull docker-daemon:anodot/streamsets:latest
podman pull docker-daemon:anodot/daria:latest
podman pull docker-daemon:postgres:9.6.19
```
2.
