## EmptyDir volumes (not persistent)

```yaml
apiVersion: extensions/v1beta1
kind: Deployment
metadata:
  labels:
    app.kubernetes.io/instance: monitoring
    app.kubernetes.io/managed-by: Tiller
    app.kubernetes.io/name: streamsets-agent
  name: streamsets-agent
  namespace: data-collector
spec:
  progressDeadlineSeconds: 600
  replicas: 1
  selector:
    matchLabels:
      app.kubernetes.io/instance: monitoring
      app.kubernetes.io/name: streamsets-agent
  strategy:
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 25%
    type: RollingUpdate
  template:
    metadata:
      labels:
        app.kubernetes.io/instance: monitoring
        app.kubernetes.io/name: streamsets-agent
    spec:
      containers:
      - image: anodot/streamsets:latest
        imagePullPolicy: IfNotPresent
        livenessProbe:
          failureThreshold: 3
          httpGet:
            path: /
            port: 18630
            scheme: HTTP
          periodSeconds: 10
          successThreshold: 1
          timeoutSeconds: 1
        name: streamsets
        ports:
        - containerPort: 18630
          name: http
          protocol: TCP
        readinessProbe:
          failureThreshold: 3
          httpGet:
            path: /
            port: 18630
            scheme: HTTP
          periodSeconds: 10
          successThreshold: 1
          timeoutSeconds: 1
        resources:
          limits:
            cpu: 3
            memory: 7Gi
          requests:
            cpu: 2
            memory: 6Gi
        env:
        - name: SDC_JAVA_OPTS
          value: -Xmx4096m -Xms4096m -server
        volumeMounts:
        - mountPath: /data
          name: sdc-data
      - command:
        - sh
        - -c
        - 'while true; do echo "The app is running with streamset_url: $STREAMSETS_URL
          and anodot_api as: $ANODOT_API_URL"; sleep 600; done'
        env:
        - name: STREAMSETS_URL
          value: http://localhost:18630
        - name: ANODOT_API_URL
          value: https://api.anodot.com:443
        image: anodot/daria:latest
        imagePullPolicy: IfNotPresent
        name: agent
        volumeMounts:
        - mountPath: /sdc-data
          name: sdc-data
        - mountPath: /usr/src/app/data
          name: agent-data
        resources:
          limits:
            cpu: 500m
            memory: 2Gi
          requests:
            cpu: 500m
            memory: 1Gi
        terminationMessagePath: /dev/termination-log
        terminationMessagePolicy: File
      dnsPolicy: ClusterFirst
      restartPolicy: Always
      securityContext: {}
      terminationGracePeriodSeconds: 30
      volumes:
      - emptyDir: {}
        name: sdc-data
      - emptyDir: {}
        name: agent-data

```

## StatefulSet with persistent volumes
1. Create `PersistentVolume`
```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: agent
  namespace: data-collector
spec:
  capacity:
    storage: 3Gi
  # volumeMode field requires BlockVolume Alpha feature gate to be enabled.
  volumeMode: Filesystem
  accessModes:
  - ReadWriteOnce
  persistentVolumeReclaimPolicy: Delete
  storageClassName: local-agent-storage
  local:
    path: /path/to/volume
  nodeAffinity:
    required:
      nodeSelectorTerms:
      - matchExpressions:
        - key: kubernetes.io/hostname
          operator: In
          values:
          - docker-desktop
```

2. Service
```yaml
apiVersion: apps/v1beta1
kind: StatefulSet
metadata:
  labels:
    app.kubernetes.io/instance: monitoring
    app.kubernetes.io/managed-by: Tiller
    app.kubernetes.io/name: streamsets-agent
  name: streamsets-agent
  namespace: data-collector
spec:
  volumeClaimTemplates:
  - metadata:
      name: storage-volume
    spec:
      accessModes:
      - ReadWriteOnce
      resources:
        requests:
          storage: 500Mi
      storageClassName: local-agent-storage
  replicas: 1
  selector:
    matchLabels:
      app.kubernetes.io/instance: monitoring
      app.kubernetes.io/name: streamsets-agent
  updateStrategy:
    type: RollingUpdate
  serviceName: "agent-headless"
  template:
    metadata:
      labels:
        app.kubernetes.io/instance: monitoring
        app.kubernetes.io/name: streamsets-agent
    spec:
      containers:
      - image: anodot/streamsets:latest
        imagePullPolicy: IfNotPresent
        livenessProbe:
          failureThreshold: 3
          httpGet:
            path: /
            port: 18630
            scheme: HTTP
          periodSeconds: 10
          successThreshold: 1
          timeoutSeconds: 1
        name: streamsets
        ports:
        - containerPort: 18630
          name: http
          protocol: TCP
        readinessProbe:
          failureThreshold: 3
          httpGet:
            path: /
            port: 18630
            scheme: HTTP
          periodSeconds: 10
          successThreshold: 1
          timeoutSeconds: 1
        resources: {}
        env:
        - name: SDC_JAVA_OPTS
          value: -Xmx4096m -Xms4096m -server
        terminationMessagePath: /dev/termination-log
        terminationMessagePolicy: File
        volumeMounts:
        - mountPath: /data
          name: storage-volume
      - command:
        - sh
        - -c
        - 'while true; do echo "The app is running with streamset_url: $STREAMSETS_URL
          and anodot_api as: $ANODOT_API_URL"; sleep 600; done'
        env:
        - name: STREAMSETS_URL
          value: http://localhost:18630
        - name: ANODOT_API_URL
          value: https://api.anodot.com:443
        image: anodot/daria:1.3.7
        imagePullPolicy: IfNotPresent
        name: agent
        resources: {}
        terminationMessagePath: /dev/termination-log
        terminationMessagePolicy: File
        volumeMounts:
        - mountPath: /sdc-data
          name: storage-volume
        - mountPath: /usr/src/app/data
          name: storage-volume
          subPath: data
      dnsPolicy: ClusterFirst
      restartPolicy: Always
      securityContext: {}
      terminationGracePeriodSeconds: 30
```
