### ReplicationController - Kubernetes
* Url:	https://kubernetes.io/docs/concepts/workloads/controllers/replicationcontroller/

* Title:	Overview of Replication Controllers
  * Url:	https://coreos.com/kubernetes/docs/latest/replication-controller.html

Each replication controller has a desired state that is managed by the application deployer.   
For example, if you increase the desired instance count from 3 to 4, the replication controller would see that one new instance needs to be created and **launch it somewhere on the cluster**. 

Replication controllers are "cheap" and you can have many of them configured in your cluster.

A Kubernetes **service deployment has, at least, two parts**. A **replication controller and a service**.

The **replication controller defines how many instances should be running, the Docker Image to use, and a name to identify the service**. Additional options can be utilized for configuration and discovery. It is a **YAML definition**.

A replication controller (RC) is a **supervisor for long-running pods**. An RC will launch a specified number of pods called replicas and makes sure that they keep running, for example when a node fails or something inside of a pod, that is, in one of its containers goes wrong.

***
Use cases for StatefulSets are:

* Deploying a clustered resource (e.g. Cassandra, Elasticsearch)
* Applications that somehow depend on each other

A **StatefulSet** manages the deployment and scaling of a set of Pods, and provides guarantees about the ordering and uniqueness of these Pods.

StatefulSets are valuable for applications that require one or more of the following.

* Stable, unique network identifiers.
* Stable, persistent storage.
* Ordered, graceful deployment and scaling.
* Ordered, graceful deletion and termination.
* Ordered, automated rolling updates.

***
Some typical uses of a DaemonSet are:

1. running a cluster storage daemon, such as **glusterd and ceph** on each node.
1. running a logs collection daemon on every node, such as **fluentd or logstash**.
1. running a node monitoring daemon on every node, such as **Prometheus Node Exporter**, collectd, Datadog agent, New Relic agent, or Ganglia gmond.

A **DaemonSet** ensures that all (or some) Nodes run a copy of a Pod. As nodes are added to the cluster, Pods are added to them. As nodes are removed from the cluster, those Pods are **garbage collected**. **Deleting a DaemonSet will clean up the Pods it created**.

***
A Job can also be used to run **multiple Pods in parallel**.

A Job creates one or more Pods and ensures that a specified number of them successfully terminate.
As Pods successfully complete, the Job tracks the successful completions. When a specified number of successful completions is reached, the Job itself is complete. **Deleting a Job will cleanup the Pods it created**.

A simple case is to create one Job object in order to reliably run one Pod to completion. The Job object will start a new Pod if the first Pod fails or is deleted (for example due to a node hardware failure or a node reboot).

***
It is not necessary to use multiple namespaces just to separate slightly different resources, such as different versions of the same software: **use labels to distinguish resources within the same namespace**.

Namespaces provide a scope for names. **Names of resources need to be unique within a namespace**, but not across namespaces. Namespaces are a way to **divide cluster resources between multiple users** (via resource quota).

The set of Pods targeted by a Service is (usually) determined by a **Label Selector**. 

***
You can use Deployments to orchestrate Pod creation, upgrades, and deletion. The Deployment manages the ReplicaSet accordingly.

While **ReplicaSets** can be used independently, today it’s mainly used by Deployments as a mechanism to orchestrate Pod creation, deletion and updates. When you use Deployments you don’t have to worry about managing the ReplicaSets that they create. **Deployments own and manage their ReplicaSets**. This actually means that **you may never need to manipulate ReplicaSet objects**: **use a Deployment instead**, and define your application in the spec section.

**Replicated Pods** are usually **created and managed as a group by an abstraction called a Controller**. 

***
## Kubernetes Master
The Kubernetes Control Plane consists of a collection of processes running on your cluster:

* The Kubernetes Master is a collection of three processes that run on a single node in your cluster, which is designated as the master node. Those processes are: **kube-apiserver**, **kube-controller-manager** and **kube-scheduler**.
* Each individual non-master node in your cluster runs two processes:
  * **kubelet**, which communicates with the Kubernetes Master.
  * **kube-proxy**, a network proxy which reflects Kubernetes networking services on each node.

***

With the top command you can display **resource usage of nodes and pods within a namespace**

```
# Show metrics for a given pod and its containers
$ kubectl top pod POD_NAME --containers               
```

***
If you need more information about your cluster, use the `cluster-info` subcommand. This will return the URL's of the most important components in your cluster.

```
$ kubectl cluster-info
```
```
Kubernetes master is running at https://10.132.0.4:6443
KubeDNS is running at https://10.132.0.4:6443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy

To further debug and diagnose cluster problems, use 'kubectl cluster-info dump'.
```

***
You can display the events using the `kubectl get events` command. This command displays events in a specific namespace.

```
$ kubectl get events --namespace default
$ kubectl describe pod last
```
***

Kubernetes captures all output of your container (STDIN and STDOUT), and stores it internally. You can get the logs using the `kubectl logs` command.

The `kubectl describe` command desribes a running resource. You need to supply the type of the resource as well as the name. And if it's running in a different namespace, supply the namespace as well.
```
$ kubectl get pods --namespace production
```
```
NAME                        READY   STATUS    RESTARTS   AGE
webserver-65cd4b4c9-vrwzn   2/2     Running   0          4m31s
```
```
$ kubectl describe pod webserver-65cd4b4c9-vrwzn --namespace production
$ kubectl logs webserver --all-containers=true  
```

```
$ kubectl describe pod nginx
```

To inspect running resources, you can use the `kubectl get` command. This will return all resources of the type you're supplying.

```
$ kubectl get pods
$ kubectl get pods --all-namespaces
$ kubectl get pods --namespace kube-system
$ kubectl get node kubernetes
```

Note that your **cluster consists of multiple namespaces**. By default, a cluster contains the **default namespaces** and the **kube-system** namespace.

Let's take a look at which resources are available on Kubernetes. For this, kubectl has a built-in explain command.

```
$ kubectl explain
```

*** 

Removing all resources defined in a Kubernetes definition can be easily done with:

```
$ kubectl delete -f <file>
$ kubectl delete -f nginx.yml
```

This will remove all resources present in the definition(s).

***

Instead of opening the file yourself and applying the changes, you can also use:

```
$ kubectl edit pod/<name>
$ kubectl edit pod/nginx 
$ CTRL + C
$ wq! #for saving file
```

This **can be used for any Kubernetes resource** by replacing pod with the resource type.

***

You can **submit definitions** to the Kubernetes API with **kubectl**:

```
kubectl create -f <file>
kubectl create -f nginx.yml
```

This will tell Kubernetes to create the desired state described in the definition file.

You can create a single file at a time, or all files in a directory at once.

```
kubectl create -f <directory>
```

***

#### simple pod definition file (nginx.yml)

```
---
apiVersion: v1
kind: Pod
metadata:
  name: nginx
  labels:
    name: nginx
spec:
  containers:
  - name: nginx
    image: nginx:1.12-alpine
    ports:
    - containerPort: 80
```

The simplest pod definition describes the **deployment of a single container**.

Pods are the **atomic unit on the Kubernetes platform**. When you create a Deployment on Kubernetes, that Deployment creates Pods with containers inside them.

Each Pod is tied to the Node where it is scheduled, and remains there until termination or deletion.

***

You interact with Kubernetes objects by submitting a **definition**. This **definition is a declaration of a desired state**.
**Desired state is a very important concept** in the Kubernetes model.

Many things present a desired state to the system, and it is **Kubernetes' responsibility to make sure that the current state matches the desired state**.

For example, when you create a Pod, you declare that you want the containers in it to be running.

If the containers happen to not be running (e.g. program failure, etc.), **Kubernetes will continue to (re-)create them** for you in order to drive them to the desired state.

This process continues **until the Pod is deleted**.

*** 

When you want to stop your application, **you need to remove it from the Kubernetes cluster**.
Removing the **deployment will also destroy any underlying containers**.
You can delete the deployment using the Kubernetes command line tool, kubectl:
```
$ kubectl delete deployment <name>
```
***

* https://instruqt.com/public/tracks/deploying-an-app-on-kubernetes/challenges/run-an-application/notes  

The **Deployment instructs Kubernetes how to create and update instances of your application**.
Once you've created a Deployment, the Kubernetes master **schedules the Pods on the individual Nodes in the cluster**.

When you create a Deployment, **you'll need to specify the container image** for your application and the number of **replicas that you want to run**.

You can create and manage a Deployment by using the Kubernetes command line interface, Kubectl.

```
kubectl run <name> --image=<container-image> --port=<container-port>
```
Kubectl uses the Kubernetes API to interact with the cluster.

### Local Kubernetes development with LXD
* https://kubernetes.io/docs/getting-started-guides/ubuntu/local/  

The purpose of using LXD on a local machine is to emulate the same deployment that a user would use in a cloud or bare metal. Each node is treated as a machine, with the same characteristics as production. **Each node is a separate container, which runs Docker containers and kubectl inside** (see Cluster Intro for more info).

***

**Services** are sets of pods with a network endpoint that can be used for **discovery and load balancing**. 
**Ingresses** (permission to enter) are collections of rules for routing external HTTP(S) traffic to services.

### Secrets and Configmaps

![](https://i.imgur.com/8jkvOnq.png)

![](https://i.imgur.com/y67JSlB.png)

### Rolling updates overview

Rolling updates allow the following actions:

1. Promote an application from one environment to another (via container image updates)
1. Rollback to previous versions
1. Continuous Integration and Continuous Delivery of applications with zero downtime

![](https://d33wubrfki0l68.cloudfront.net/678bcc3281bfcc588e87c73ffdc73c7a8380aca9/703a2/docs/tutorials/kubernetes-basics/public/images/module_06_rollingupdates2.svg)

Users expect applications to be available all the time and developers are expected to deploy new versions of them several times a day. In Kubernetes this is done with **rolling updates**. Rolling updates allow Deployments' update to take place with zero downtime by incrementally updating Pods instances with new ones. The new Pods will be scheduled on Nodes with available resources.

![](https://i.imgur.com/KdNrijB.png)

### Scaling overview

Scaling out a Deployment will ensure new Pods are created and scheduled to Nodes with available resources. Scaling will **increase the number of Pods to the new desired state**. Kubernetes also supports autoscaling of Pods, but it is outside of the scope of this tutorial. Scaling to zero is also possible, and it will terminate all Pods of the specified Deployment.

Running multiple instances of an application will require a way to distribute the traffic to all of them. **Services have an integrated load-balancer that will distribute network traffic to all Pods** of an exposed Deployment. Services will monitor continuously the running Pods using endpoints, to ensure the traffic is sent only to available Pods.

![](https://d33wubrfki0l68.cloudfront.net/043eb67914e9474e30a303553d5a4c6c7301f378/0d8f6/docs/tutorials/kubernetes-basics/public/images/module_05_scaling1.svg)

![](https://d33wubrfki0l68.cloudfront.net/30f75140a581110443397192d70a4cdb37df7bfc/b5f56/docs/tutorials/kubernetes-basics/public/images/module_05_scaling2.svg)

**Scaling** is accomplished by **changing the number of replicas** in a Deployment

**Labels** are key/value pairs attached to objects and can be used in any number of ways:

1. Designate objects for **development, test, and production**
1. Embed version tags
1. Classify an object using tags

![](https://d33wubrfki0l68.cloudfront.net/b964c59cdc1979dd4e1904c25f43745564ef6bee/f3351/docs/tutorials/kubernetes-basics/public/images/module_04_labels.svg)

### Services and Labels
* https://kubernetes.io/docs/tutorials/kubernetes-basics/expose/expose-intro/#services-and-labels
* http://kubernetes.io/docs/user-guide/services/

A **Service routes traffic across a set of Pods**. Services are the abstraction that allow pods to die and replicate in Kubernetes without impacting your application. Discovery and routing among dependent Pods (such as the frontend and backend components in an application) is handled by Kubernetes Services.

![](https://d33wubrfki0l68.cloudfront.net/cc38b0f3c0fd94e66495e3a4198f2096cdecd3d5/ace10/docs/tutorials/kubernetes-basics/public/images/module_04_services.svg)

A **Service** in Kubernetes is an **abstraction which defines a logical set of Pods** and a policy by which to access them. Services enable a **loose coupling between dependent Pods**. A Service is defined using YAML (preferred) or JSON, like all Kubernetes objects. The set of Pods targeted by a Service is usually determined by a LabelSelector (see below for why you might want a Service without including selector in the spec).

Kubernetes **Pods are mortal**. Pods in fact have a lifecycle. When a worker node dies, the Pods running on the Node are also lost. A **ReplicationController** might then dynamically drive the cluster back to desired state via creation of new Pods to keep your application running.

![](https://i.imgur.com/UsIivNU.png)

### Node overview

A node is a worker machine in Kubernetes and may be a VM or physical machine, depending on the cluster. Multiple Pods can run on one Node.

![](https://d33wubrfki0l68.cloudfront.net/5cb72d407cbe2755e581b6de757e0d81760d5b86/a9df9/docs/tutorials/kubernetes-basics/public/images/module_03_nodes.svg)

A Pod always runs on a Node. A Node is a worker machine in Kubernetes and may be either a virtual or a physical machine, depending on the cluster. Each Node is managed by the Master.

Containers should only be scheduled together in a single Pod if they are tightly coupled and need to share resources such as disk.

### pods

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