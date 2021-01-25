
1. Install PostgreSQL database

- Add helm repo 
  
```
helm repo add bitnami https://charts.bitnami.com/bitnami
```

- Create values file 
```yaml
image:
  tag: "10.12.0"
postgresqlDatabase: agent
postgresqlUsername: postgres
postgresqlPassword: postgres
persistence:
  size: "2Gi"
```
- Install release 
```
helm install -f postgres-values.yaml agent-db bitnami/postgresql 
```

2. Install Streamsets engine

- Add helm repo 
  
```
helm repo add anodot https://anodot.github.io/helm-charts
```

- Install release 
```
helm install streamsets anodot/streamsets --set streamsets.tag=3.4.0,persistence.enabled=true 
```

3. Install the agent

- Create values file 
```yaml
image:
  tag: 3.4.0
env:
- name: AGENT_DB_HOST
  value: "agent-db-postgresql"
- name: AGENT_DB_USER
  value: 'postgres'
- name: AGENT_DB_PASSWORD
  value: 'postgres'
- name: AGENT_DB
  value: 'agent'
- name: HOSTNAME
  value: 'agent'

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