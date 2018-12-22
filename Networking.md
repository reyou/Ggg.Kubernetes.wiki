***
### Load Balancer

When a service requests a Load Balancer, the provider will allocate one from the 10.10.0.0/26 range defined in the configuration.

```
master $ cat loadbalancer.yaml
apiVersion: v1
kind: Service
metadata:
  name: webapp1-loadbalancer-svc
  labels:
    app: webapp1-loadbalancer
spec:
  type: LoadBalancer
  ports:
  - port: 80
  selector:
    app: webapp1-loadbalancer
---
apiVersion: extensions/v1beta1
kind: Deployment
metadata:
  name: webapp1-loadbalancer-deployment
spec:
  replicas: 2
  template:
    metadata:
      labels:
        app: webapp1-loadbalancer
    spec:
      containers:
      - name: webapp1-loadbalancer-pod
        image: katacoda/docker-http-server:latest
        ports:
        - containerPort: 80
---
```
```
master $ kubectl get svc

NAME                               TYPE           CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
kubernetes                         ClusterIP      10.96.0.1        <none>        443/TCP        4m
webapp1-clusterip-svc              ClusterIP      10.109.193.221   <none>        80/TCP         3m
webapp1-clusterip-targetport-svc   ClusterIP      10.105.82.62     <none>        8080/TCP       3m
webapp1-externalip-svc             ClusterIP      10.104.0.143     172.17.0.31   80/TCP         2m
webapp1-loadbalancer-svc           LoadBalancer   10.96.109.167    10.10.0.1     80:30130/TCP   47s
webapp1-nodeport-svc               NodePort       10.106.35.240    <none>        80:30080/TCP   3m
```

The service **can now be accessed via the IP address assigned**, in this case from the 10.10.0.0/26 range.

***
### External IPs
Another approach to making a service available outside of the cluster is via External IP addresses.

***
### Ingress

* Title:	Kubernetes NodePort vs LoadBalancer vs Ingress? When should I use what?
  * Url:	https://medium.com/google-cloud/kubernetes-nodeport-vs-loadbalancer-vs-ingress-when-should-i-use-what-922f010849e0

Ingress is actually **NOT a type of service**. Instead, it sits in front of multiple services and act as a “**smart router**” or **entrypoint into your cluster**.

You can do a lot of different things with an Ingress, and there are many types of Ingress controllers that have different capabilities.

![](https://cdn-images-1.medium.com/max/800/1*KIVa4hUVZxg-8Ncabo8pdg.png)

```
apiVersion: extensions/v1beta1
kind: Ingress
metadata:
  name: my-ingress
spec:
  backend:
    serviceName: other
    servicePort: 8080
  rules:
  - host: foo.mydomain.com
    http:
      paths:
      - backend:
          serviceName: foo
          servicePort: 8080
  - host: mydomain.com
    http:
      paths:
      - path: /bar/*
        backend:
          serviceName: bar
          servicePort: 8080
```

***
### NodePort

* Title:	Kubernetes NodePort vs LoadBalancer vs Ingress? When should I use what?
  * Url:	https://medium.com/google-cloud/kubernetes-nodeport-vs-loadbalancer-vs-ingress-when-should-i-use-what-922f010849e0

A **NodePort service is the most primitive way to get external traffic directly to your service**. NodePort, as the name implies, **opens a specific port on all the Nodes (the VMs)**, and any traffic that is sent to this port is forwarded to the service.

![](https://cdn-images-1.medium.com/max/800/1*CdyUtG-8CfGu2oFC5s0KwA.png)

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
```
master $ kubectl get svc

NAME                               TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
kubernetes                         ClusterIP   10.96.0.1        <none>        443/TCP        34mwebapp1-clusterip-svc              ClusterIP   10.109.148.137   <none>        80/TCP         24m
webapp1-clusterip-targetport-svc   ClusterIP   10.103.149.213   <none>        8080/TCP       14m
webapp1-nodeport-svc               NodePort    10.110.218.232   <none>        80:30080/TCP   6m
```
```
master $ kubectl describe svc/webapp1-nodeport-svc

Name:                     webapp1-nodeport-svc
Namespace:                default
Labels:                   app=webapp1-nodeport
Annotations:              kubectl.kubernetes.io/last-applied-configuration={"apiVersion":"v1","kind":"Service","metadata":{"annotations":{},"labels":{"app":"webapp1-nodeport"},"name":"webapp1-nodeport-svc","namespace":"default...
Selector:                 app=webapp1-nodeportType:                     NodePort
IP:                       10.110.218.232
Port:                     <unset>  80/TCP
TargetPort:               80/TCP
NodePort:                 <unset>  30080/TCP
Endpoints:                10.32.0.8:80,10.32.0.9:80
Session Affinity:         None
External Traffic Policy:  Cluster
Events:                   <none>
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

