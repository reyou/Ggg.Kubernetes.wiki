***
### NodePort

While TargetPort and ClusterIP make it available to inside the cluster, the **NodePort exposes the service on each Node’s IP via the defined static port**. No matter which Node within the cluster is accessed, the service will be reachable based on the port number defined.

When viewing the service definition, **notice the additional type and NodePort property** defined cat nodeport.yaml

```
master $ cat nodeport.yaml

apiVersion: v1
kind: Service
metadata:
  name: webapp1-nodeport-svc
  labels:
    app: webapp1-nodeport
spec:
  type: NodePort
  ports:
  - port: 80
    nodePort: 30080  
  selector: 
    app: webapp1-nodeport
---
apiVersion: extensions/v1beta1
kind: Deployment
metadata:
  name: webapp1-nodeport-deployment
spec:
  replicas: 2
  template:    metadata:
      labels:
        app: webapp1-nodeport
    spec:
      containers:
      - name: webapp1-nodeport-pod
        image: katacoda/docker-http-server:latest
        ports:
        - containerPort: 80
---
```

***
### Target Ports

Target ports allows us to **separate the port the service is available on from the port the application is listening on**. TargetPort is the **Port which the application is configured to listen on**. Port is how the application will be accessed from the outside.

```
master $ cat clusterip-target.yaml
apiVersion: v1
kind: Service
metadata:
  name: webapp1-clusterip-targetport-svc
  labels:
    app: webapp1-clusterip-targetport
spec:
  ports:
  - port: 8080
    targetPort: 80
  selector:
    app: webapp1-clusterip-targetport
---
apiVersion: extensions/v1beta1
kind: Deployment
metadata:
  name: webapp1-clusterip-targetport-deployment
spec:
  replicas: 2
  template:
    metadata:
      labels:
        app: webapp1-clusterip-targetport
    spec:
      containers:
      - name: webapp1-clusterip-targetport-pod
        image: katacoda/docker-http-server:latest
        ports:
        - containerPort: 80
---
```

See target port below:

```
master $ kubectl describe svc/webapp1-clusterip-targetport-svc
Name:              webapp1-clusterip-targetport-svc
Namespace:         default
Labels:            app=webapp1-clusterip-targetport
Annotations:       kubectl.kubernetes.io/last-applied-configuration={"apiVersion":"v1","kind":"Service","metadata":{"annotations":{},"labels":{"app":"webapp1-clusterip-targetport"},"name":"webapp1-clusterip-targetport-s...
Selector:          app=webapp1-clusterip-targetport
Type:              ClusterIP
IP:                10.103.149.213
Port:              <unset>  8080/TCP
TargetPort:        80/TCP
Endpoints:         10.32.0.6:80,10.32.0.7:80
Session Affinity:  None
Events:            <none>
```

***

### cluster ip

Cluster IP is the **default approach when creating a Kubernetes Service**. The service is allocated an internal IP that other components can use to access the pods.

By having a **single IP address** it enables the service to be load balanced across multiple Pods.

* Title:	containers - What's the difference between ClusterIP, NodePort and LoadBalancer service types in Kubernetes? - Stack Overflow
  * Url:	https://stackoverflow.com/questions/41509439/whats-the-difference-between-clusterip-nodeport-and-loadbalancer-service-types

A cluster IP is the virtual IP that represents your clustered service. **Typically this is the IP assigned** to your clustered service on your **load balancer**.

```
master $ cat clusterip.yaml

apiVersion: v1
kind: Service
metadata:
  name: webapp1-clusterip-svc
  labels:
    app: webapp1-clusterip
spec:
  ports:
  - port: 80
  selector:
    app: webapp1-clusterip
---
apiVersion: extensions/v1beta1
kind: Deployment
metadata:
  name: webapp1-clusterip-deployment
spec:
  replicas: 2
  template:
    metadata:
      labels:
        app: webapp1-clusterip
    spec:
      containers:
      - name: webapp1-clusterip-pod
        image: katacoda/docker-http-server:latest
        ports:
        - containerPort: 80
```

```
master $ kubectl get svc

NAME                    TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)   AGE
kubernetes              ClusterIP   10.96.0.1        <none>        443/TCP   12m
webapp1-clusterip-svc   ClusterIP   10.109.148.137   <none>        80/TCP    2m
```

```
master $ kubectl get pods

NAME                                            READY     STATUS    RESTARTS   AGE
webapp1-clusterip-deployment-7fd8b9674b-6wdgs   1/1       Running   0          1m
webapp1-clusterip-deployment-7fd8b9674b-fxlxj   1/1       Running   0          1m
```

```
master $ kubectl describe svc/webapp1-clusterip-svc

Name:              webapp1-clusterip-svc
Namespace:         default
Labels:            app=webapp1-clusterip
Annotations:       kubectl.kubernetes.io/last-applied-configuration={"apiVersion":"v1","kind":"Service","metadata":{"annotations":{},"labels":{"app":"webapp1-clusterip"},"name":"webapp1-clusterip-svc","namespace":"defau...
Selector:          app=webapp1-clusterip
Type:              ClusterIP
IP:                10.109.148.137
Port:              <unset>  80/TCP
TargetPort:        80/TCP
Endpoints:         10.32.0.4:80,10.32.0.5:80
Session Affinity:  NoneEvents:            <none>
```

***

Kubernetes have advanced networking capabilities that allow **Pods and Services to communicate** inside the cluster's network and externally.

In this scenario, you will learn the following types of Kubernetes services.

1. Cluster IP
1. Target Ports
1. NodePort
1. External IPs
1. Load Balancer

Kubernetes Services are an abstract that defines a policy and approach on how to access a set of Pods. The set of Pods accessed via a Service is based on a Label Selector.

