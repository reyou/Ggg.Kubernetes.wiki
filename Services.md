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

