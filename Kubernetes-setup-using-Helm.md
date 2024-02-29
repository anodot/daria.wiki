**Supported helm version**: helm2

1. Install PostgreSQL database

- Add helm repo 
  
```
helm repo add bitnami https://charts.bitnami.com/bitnami
```

- Create values file 
```yaml
image:
  tag: "15.6.0"

auth:
  postgresPassword: postgres
  database: agent
  username: postgres
  password: postgres

primary:
  persistence:
    size: "2Gi"
```
- Install release 
```
helm install -f postgres-values.yaml agent-db bitnami/postgresql --version 11.6.17
```

2. Install StreamSets engine
- Create values file. Change tag value to the latest agent release version
```yaml
persistence:
  enabled: true
streamsets:
  tag: 3.53.1
  env:
    SDC_JAVA_OPTS: "-Xmx6096m -Xms6096m -server"
  resources:
    limits:
     cpu: 2
     memory: 8Gi
    requests:
     cpu: 2
     memory: 8Gi

podSecurityContext:
  fsGroup: 20159
```

- Add helm repo 
  
```
helm repo add anodot https://anodot.github.io/helm-charts
```

- Install release 
```
helm install -f streamsets-values.yaml streamsets anodot/streamsets
```

3. Install the agent

- Create values file. Change tag value to the latest agent release version 
```yaml
image:
  tag: 3.53.1
env:
- name: AGENT_DB_HOST
  value: "agent-db-postgresql"
- name: AGENT_DB_USER
  value: 'postgres'
- name: AGENT_DB_PASSWORD
  value: 'postgres'
- name: AGENT_DB
  value: 'agent'
- name: LISTEN_PORT
  value: '8080'

resources:
  limits:
    cpu: 1
    memory: 2Gi
  requests:
    cpu: 1
    memory: 2Gi

```
- Install release 
```
helm install -f agent-values.yaml anodot-agent anodot/anodot-agent
```

4. Access agent CLI:
```
POD=$(kubectl get pod -l app.kubernetes.io/name=anodot-agent -o jsonpath="{.items[].metadata.name}")
kubectl exec -ti $POD -- bash
```

[Basic config flow](https://github.com/anodot/daria/wiki#basic-flow)


### Resources
More pipelines you create, more resources will be required by streamsets pod. To add more resources do
```
kubectl edit sts streamsets-agent
```
Edit resources for the pod

Edit java heap size in the environmental variable and resources for the container. Increase Xmx and Xms sizes 

```yaml
...
    containers:
    - env:
        - name: SDC_JAVA_OPTS
          value: -Xmx6144m -Xms6144m -server
      resources:
        limits:
          cpu: 2
          memory: 8Gi
        requests:
          cpu: 2
          memory: 8Gi
        
...
```