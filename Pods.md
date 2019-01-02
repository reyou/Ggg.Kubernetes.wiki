# pods

![](https://d33wubrfki0l68.cloudfront.net/fe03f68d8ede9815184852ca2a4fd30325e5d15a/98064/docs/tutorials/kubernetes-basics/public/images/module_03_pods.svg)

![](https://i.imgur.com/ZgOd0Ha.png)

A Pod is a Kubernetes abstraction that represents a **group of one or more application containers** (such as Docker or rkt), and some shared resources for those containers. Those resources include:

1. Shared storage, as Volumes
1. Networking, as a unique cluster IP address
1. Information about how to run each container, such as the container image version or specific ports to use

a Pod might include both the container with your Node.js app as well as a different container that feeds the data to be published by the Node.js webserver. The containers in a Pod share an IP Address and port space, are always co-located and co-scheduled, and run in a shared context on the same Node.

**Pods are the atomic unit on the Kubernetes platform**. When we create a Deployment on Kubernetes, that Deployment creates Pods with containers inside them (as opposed to creating containers directly). Each Pod is tied to the Node where it is scheduled, and remains there until termination (according to restart policy) or deletion. In case of a Node failure, identical Pods are scheduled on other available Nodes in the cluster.

The kubectl command **can create a proxy that will forward communications into the cluster-wide**, private network. The proxy can be terminated by pressing control-C and won't show any output while its running.

**Pods** that are running inside Kubernetes are running on a private, isolated network. By default they are **visible from other pods and services within the same kubernetes cluster**, but not outside that network. When we use kubectl, we're interacting through an API endpoint to communicate with our application.

## Examples
### alpine-curl

```
apiVersion: v1
kind: Pod
metadata:
  name: curlpod
spec:
  containers:
  - name: curlcontainer
    image: byrnedo/alpine-curl
    # Just spin & wait forever
    command: [ "sh", "-c", "--" ]
    args: ["while true; do sleep 30; done;"]
```