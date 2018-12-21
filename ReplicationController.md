### ReplicationController - Kubernetes
* Url:	https://kubernetes.io/docs/concepts/workloads/controllers/replicationcontroller/

* Title:	Overview of Replication Controllers
  * Url:	https://coreos.com/kubernetes/docs/latest/replication-controller.html


**When a replication controller is deleted, the pods matching its label query aren't terminated**. There are two reasons for this: 

1. First, the pods **may still be in active rotation for a service**. 
2. Second, **another replication controller may have an overlapping label** query and will continue to utilize the pods.

To execute a **rolling deployment without downtime** you need **three Kubernetes objects**: 
1. a service and two replication controllers, 
2. one for version 1 and one for version 2.

A **common pattern for deploying a new version of an application** is to **create a new replication controller per deployment**. Creation can be done manually by a developer or automated via the API as part of a **CI/CD pipeline**. Different deployment models are possible depending on your treatment of the labels on the pods created.

![](https://coreos.com/kubernetes/docs/latest/img/rolling-deploy.svg)

Like all Kubernetes features, the replication controller makes use of **label queries to inspect only the pods** that it is responsible for. For example, a "**frontend webapp**" replication controller might be responsible for all pods matching the labels `app=webapp` and `role=frontend`. The pod template should contain these labels in order for the replication controller to manage the pods that it creates.

![](https://coreos.com/kubernetes/docs/latest/img/controller.svg)

Each replication controller has a desired state that is managed by the application deployer.   
For example, if you increase the desired instance count from 3 to 4, the replication controller would see that one new instance needs to be created and **launch it somewhere on the cluster**. 

Replication controllers are "cheap" and you can have many of them configured in your cluster.

A Kubernetes **service deployment has, at least, two parts**. A **replication controller and a service**.

The **replication controller defines how many instances should be running, the Docker Image to use, and a name to identify the service**. Additional options can be utilized for configuration and discovery. It is a **YAML definition**.

A replication controller (RC) is a **supervisor for long-running pods**. An RC will launch a specified number of pods called replicas and makes sure that they keep running, for example when a node fails or something inside of a pod, that is, in one of its containers goes wrong.

#### Here's an example replication controller definition:

```
apiVersion: v1
kind: ReplicationController
metadata:
  name: nginx-controller
spec:
  replicas: 2
  selector:
    role: load-balancer
  template:
    metadata:
      labels:
        role: load-balancer
    spec:
      containers:
        - name: nginx
          image: coreos/nginx
          ports:
            - containerPort: 80
```