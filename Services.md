### Exposing the Service

For some parts of your applications you may want to expose a Service onto an external IP address. Kubernetes supports two ways of doing this: **NodePorts and LoadBalancers**. The Service created in the last section already used NodePort, so your nginx HTTPS replica is ready to serve traffic on the internet if your node has a public IP.

### Namespace

Services have dedicated IP addresses and are available to the Container via DNS, if DNS addon is enabled. 

When you create a Service, it creates a corresponding DNS entry. 
This entry is of the form 

```
<service-name>.<namespace-name>.svc.cluster.local
```
 
which means that if a container just uses <service-name>, it will resolve to the service 
which is local to a namespace. 

This is useful for using the same configuration across multiple namespaces such as 
Development, Staging and Production. 

If you want to reach across namespaces, you need to use the fully qualified domain name (FQDN).

***

* Title:	containers - What's the difference between ClusterIP, NodePort and LoadBalancer service types in Kubernetes? - Stack Overflow
  * Url:	https://stackoverflow.com/questions/41509439/whats-the-difference-between-clusterip-nodeport-and-loadbalancer-service-types/54001483#54001483

* Title:	Kubernetes: Exposing Pods as a Service
  * Url:	https://www.stratoscale.com/blog/kubernetes/kubernetes-exposing-pods-service/

* https://10.152.183.70/#!/deployment?namespace=default
```
$ microk8s.kubectl expose deployment wordpress --type=NodePort --name wordpressnodeport
```

### NodePort
```
{
  "kind": "Service",
  "apiVersion": "v1",
  "metadata": {
    "name": "wordpressnodeport",
    "namespace": "default",       
    "labels": {
      "app": "wordpress"
    }
  },
  "spec": {
    "ports": [
      {
        "protocol": "TCP",
        "port": 80,
        "targetPort": 8080,
        "nodePort": 31865       
      }
    ],
    "selector": {
      "app": "wordpress",
      "tier": "frontend"
    },
    "type": "NodePort"
  }
}
```

### ClusterIP
```
{
  "kind": "Service",
  "apiVersion": "v1",
  "metadata": {
    "name": "clusterip",
    "namespace": "default",  
    "labels": {
      "run": "source-ip-app"
    }
  },
  "spec": {
    "ports": [
      {
        "protocol": "TCP",
        "port": 80,
        "targetPort": 8080
      }
    ],
    "selector": {
      "run": "source-ip-app"
    },   
    "type": "ClusterIP",
  },
  "status": {
    "loadBalancer": {}
  }
}
```

### docker - kubernetes service external ip pending - Stack Overflow
Url:	https://stackoverflow.com/questions/44110876/kubernetes-service-external-ip-pending

> It looks like you are using a custom Kubernetes Cluster (using minikube, kubeadm or the like). In this case, there is no LoadBalancer integrated (unlike AWS or Google Cloud). With this default setup, you can only use NodePort (more info here: https://kubernetes.io/docs/concepts/services-networking/service/#type-nodeport) or an Ingress Controller. With the Ingress Controller you can setup a domain name which maps to your pod (more information here: https://kubernetes.io/docs/concepts/services-networking/ingress/#ingress-controllers)

![](https://i.imgur.com/XR7rKqP.png)

### Services and Labels
* https://kubernetes.io/docs/tutorials/kubernetes-basics/expose/expose-intro/#services-and-labels
* http://kubernetes.io/docs/user-guide/services/

A **Service routes traffic across a set of Pods**. Services are the abstraction that allow pods to die and replicate in Kubernetes without impacting your application. Discovery and routing among dependent Pods (such as the frontend and backend components in an application) is handled by Kubernetes Services.

![](https://d33wubrfki0l68.cloudfront.net/cc38b0f3c0fd94e66495e3a4198f2096cdecd3d5/ace10/docs/tutorials/kubernetes-basics/public/images/module_04_services.svg)

![](https://camo.githubusercontent.com/f255e9ce2e75a9f834fb16fb3be442c9d11d127e/68747470733a2f2f636f72656f732e636f6d2f6b756265726e657465732f646f63732f6c61746573742f696d672f726f6c6c696e672d6465706c6f792e7376673f73616e6974697a653d74727565)

A **Service** in Kubernetes is an **abstraction which defines a logical set of Pods** and a policy by which to access them. Services enable a **loose coupling between dependent Pods**. A Service is defined using YAML (preferred) or JSON, like all Kubernetes objects. The set of Pods targeted by a Service is usually determined by a LabelSelector (see below for why you might want a Service without including selector in the spec).

Kubernetes **Pods are mortal**. Pods in fact have a lifecycle. When a worker node dies, the Pods running on the Node are also lost. A **ReplicationController** might then dynamically drive the cluster back to desired state via creation of new Pods to keep your application running.

![](https://i.imgur.com/UsIivNU.png)

***
### Headless Service
* Title:	What is the use of a headless service in Kubernetes? - Quora
  * Url:	https://www.quora.com/What-is-the-use-of-a-headless-service-in-Kubernetes

```
$ kubectl get pods
NAME         READY    STATUS    RESTARTS    AGE 
djangoapp-0   1/1    Running       0        31m 
djangoapp-1   1/1    Running       0        31m         
djangoapp-2   1/1    Running       0        31m
 
##djangoservice.yaml
apiVersion: v1 
kind: Service 
metadata: 
  name: djangoapp-server 
  labels: 
    app: djangoapp
spec: 
  clusterIP: None
  ports: 
  - port: 8080 
    name: server 
selector:
  app: djangoapp
```

Standard service - you will get the clusterIP value:
````
$ kubectl exec djangoapp-0 -- nslookup djangoapp 
Server: 10.0.0.12 
Address: 10.0.0.12#51
 
Name: djangoapp.default.svc.cluster.local 
Address: 10.0.0.210
````
Headless service - you will get the IP of each Pod:
````
$ kubectl exec djangoapp-0 -- nslookup djangoapp 
Server: 10.0.0.12 
Address: 10.0.0.12#51 
 
Name: djangoapp.default.svc.cluster.local 
Address: 172.17.0.1 
Name: djangoapp.default.svc.cluster.local 
Address: 172.17.0.2 
Name: djangoapp.default.svc.cluster.local 
Address: 172.17.0.3
````

![](https://i.imgur.com/Dsf5s0m.png)
***

The easiest way to create a Service and expose an app is by using kubectl expose. For example

```
$ kubectl expose deployment <deploymentname> --port=80 --target-port=8080
See kubectl expose --help for more options
```
***

Services can be defined as one of several types

1. ClusterIP - the **default type**, used to connect applications within your cluster
1. NodePort - exposing a **specific port on the node your application** is running on
1. LoadBalancer - creating an **external loadbalancer** with a supported cloud provider

A Service defines **how an application is exposed on your cluster**.

In order to **connect several applications within your Kubernetes cluster**, or to be able to **connect to an app from outside your cluster**, resources called "**Services**" are used.

