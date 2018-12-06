### Deploying your first app on Kubernetes

You can **create and manage a Deployment** by using the Kubernetes command line interface, **Kubectl**. Kubectl uses the Kubernetes API to interact with the cluster. Applications need to be packaged into one of the **supported container formats** in order to be deployed on Kubernetes

![](https://d33wubrfki0l68.cloudfront.net/152c845f25df8e69dd24dd7b0836a289747e258a/4a1d2/docs/tutorials/kubernetes-basics/public/images/module_02_first_app.svg)

Once you've created a **Deployment**, the Kubernetes **master schedules mentioned application** instances onto individual Nodes in the cluster.

***

When you deploy applications on Kubernetes, **you tell the master to start the application containers**. The master **schedules** the containers to run on the cluster's nodes. The nodes communicate with the master using the Kubernetes API, which the master exposes. End users can also use the Kubernetes API directly to interact with the cluster.

***

**The Master is responsible for managing the cluster**. The master coordinates all activities in your cluster, such as scheduling applications, maintaining applications' desired state, scaling applications, and rolling out new updates.

A node is a **VM or a physical computer that serves as a worker machine** in a Kubernetes cluster. Each node has a **Kubelet**, which is an agent for managing the node and communicating with the Kubernetes master. The node should also have tools for handling container operations, such as **Docker or rkt**. A Kubernetes cluster that handles production traffic **should have a minimum of three nodes**.

### Cluster Diagram

![](https://d33wubrfki0l68.cloudfront.net/99d9808dcbf2880a996ed50d308a186b5900cec9/40b94/docs/tutorials/kubernetes-basics/public/images/module_01_cluster.svg)

***
* https://kubernetes.io/
* Container Network Interface Specification
  * https://github.com/containernetworking/cni/blob/master/SPEC.md

***

https://kubernetes.io/docs/tutorials/kubernetes-basics/create-cluster/cluster-intro/  
A Kubernetes cluster consists of two types of resources:  

1. The Master coordinates the cluster
2. Nodes are the workers that run applications

Kubernetes is an open-source container-orchestration system for automating deployment, scaling and management of containerized applications. It was originally designed by Google and is now maintained by the Cloud Native Computing Foundation.
***
![](https://i.imgur.com/MJeXtDT.png)