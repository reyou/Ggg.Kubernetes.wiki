DaemonSets are **similar to Deployments** in that they both **create Pods**, and those Pods have processes **which are not expected to terminate** (e.g. web servers, storage servers).

**Use a Deployment** for stateless services, like frontends, where scaling up and down the number of replicas and rolling out updates are more important than controlling exactly which host the Pod runs on. 

**Use a DaemonSet** when **it is important that a copy of a Pod always run on all or certain hosts**, and when it needs to start before other Pods.

***

Use a **DaemonSet** instead of a **ReplicaSet** for pods that provide a **machine-level function**, such as machine **monitoring or machine logging**. 

These pods have a lifetime that is tied to a machine lifetime: the pod **needs to be running on the machine before other pods start**, and are safe to terminate when the machine is otherwise ready to be rebooted/shutdown.

### Examples

````
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: fluentd-elasticsearch
  namespace: default
  labels:
    k8s-app: fluentd-logging
spec:
  selector:
    matchLabels:
      name: fluentd-elasticsearch
  template:
    metadata:
      labels:
        name: fluentd-elasticsearch
    spec:
      tolerations:
      - key: node-role.kubernetes.io/master
        effect: NoSchedule
      containers:
      - name: fluentd-elasticsearch
        image: k8s.gcr.io/fluentd-elasticsearch:1.20
        resources:
          limits:
            memory: 200Mi
          requests:
            cpu: 100m
            memory: 200Mi
        volumeMounts:
        - name: varlog
          mountPath: /var/log
        - name: varlibdockercontainers
          mountPath: /var/lib/docker/containers
          readOnly: true
      terminationGracePeriodSeconds: 30
      volumes:
      - name: varlog
        hostPath:
          path: /var/log
      - name: varlibdockercontainers
        hostPath:
          path: /var/lib/docker/containerss
````