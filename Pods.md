### The Scheduler only cares about requests, not actual usage.

![](https://i.imgur.com/jk1UCsc.png)

### Title:	Mebibyte - Wikipedia
  * Url:	https://en.wikipedia.org/wiki/Mebibyte

* Title:	Kubernetes best practices: Resource requests and limits | Google Cloud Blog
  * Url:	https://cloud.google.com/blog/products/gcp/kubernetes-best-practices-resource-requests-and-limits

```
1 MiB = 2^20 bytes = 1024 kibibytes = 1 048 576 bytes
100 MiB = 104 Megabyte
1024 MiB = 1 gibibyte (GiB) = 1.07374 Gigabyte
```

```
resources:
  requests:
    memory: 50Mi
    cpu: 50m
  limits:
    memory: 100Mi
    cpu: 100m
```

The unit suffix m stands for “**thousandth of a core**,” so this resources object specifies that the container process needs **50/1000 of a core (5%)** and is allowed to use at most **100/1000 of a core (10%)**. Likewise 2000m would be two full cores, which can also be specified as 2 or 2.0. 

The unit suffix **Mi** stands for **mebibytes**, and so this resource object specifies that the container needs **50 Mi and can use at most 100 Mi**. Memory resources are defined in bytes. Normally, you give a **mebibyte value for memory (this is basically the same thing as a megabyte**), but you can give anything from bytes to petabytes.

* * * 

### SSH into pod

```
$ microk8s.kubectl get pods
$ microk8s.kubectl exec -it <pod-name> -- /bin/bash
$ microk8s.kubectl exec -it my-nginx-64fc468bd4-kbn85 -- /bin/bash
```

### Connecting Applications with Services - Kubernetes

Kubernetes assumes that pods can communicate with other pods, regardless of which host they land on. We give every pod its own **cluster-private-IP address** so you do not need to explicitly create links between pods or mapping container ports to host ports. This means that **containers within a Pod can all reach each other’s ports on localhost**, and all pods in a cluster can see each other without NAT. 

***

### Pod lifetime
Three types of controllers are available:

1. **Use a Job for Pods that are expected to terminate**, for example, batch computations. Jobs are appropriate only for Pods with **restartPolicy** equal to **OnFailure** or **Never**.

1. Use a ReplicationController, ReplicaSet, or Deployment for Pods that are not expected to terminate, for example, web servers. **ReplicationControllers** are appropriate only for Pods with a **restartPolicy** of **Always**.

1. Use a **DaemonSet** for Pods that need to run **one per machine**, because they provide a machine-specific system service.

***
Once bound to a node, a Pod **will never be rebound to another node**.
***

In general, users shouldn’t need to create pods directly. **They should almost always use controllers even for singletons, for example, Deployments**. Controllers provide self-healing with a cluster scope, as well as replication and rollout management. Controllers like StatefulSet can also provide support to stateful pods.
***
Containers within a **pod share an IP address and port space**, and can find each other via **localhost**. They can also communicate with each other using standard inter-process communications like SystemV semaphores or POSIX shared memory. **Containers in different pods have distinct IP addresses and can not communicate by IPC** without special configuration. These containers usually communicate with each other **via Pod IP addresses**.

***

* Title:	Pod Overview - Kubernetes
  * Url:	https://kubernetes.io/docs/concepts/workloads/pods/pod-overview/#working-with-pods

You’ll **rarely create individual Pods directly** in Kubernetes–even singleton Pods. This is because Pods are designed as relatively ephemeral, disposable entities. When a Pod gets created (directly by you, or indirectly by a Controller), it is scheduled to run on a Node in your cluster. The Pod remains on that Node until the process is terminated, the pod object is deleted, the pod is evicted for lack of resources, or the Node fails.

**Pods do not, by themselves, self-heal**. If a Pod is scheduled to a Node that fails, or if the scheduling operation itself fails, the Pod is deleted; likewise, a **Pod won’t survive an eviction due to a lack of resources or Node maintenance**. Kubernetes uses a higher-level abstraction, called a **Controller**, that handles the work of managing the relatively disposable Pod instances. Thus, while it is possible to use Pod directly, it’s **far more common in Kubernetes to manage your pods using a Controller**. See Pods and Controllers for more information on how Kubernetes uses Controllers to implement Pod scaling and healing.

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

### busybox
```
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
  labels:
    app: myapp
spec:
  containers:
  - name: myapp-container
    image: busybox
    command: ['sh', '-c', 'echo Hello Kubernetes! && sleep 3600']
```

### Advanced liveness probe example
```
apiVersion: v1
kind: Pod
metadata:
  labels:
    test: liveness
  name: liveness-http
spec:
  containers:
  - args:
    - /server
    image: k8s.gcr.io/liveness
    livenessProbe:
      httpGet:
        # when "host" is not defined, "PodIP" will be used
        # host: my-host
        # when "scheme" is not defined, "HTTP" scheme will be used. Only "HTTP" and "HTTPS" are allowed
        # scheme: HTTPS
        path: /healthz
        port: 8080
        httpHeaders:
        - name: X-Custom-Header
          value: Awesome
      initialDelaySeconds: 15
      timeoutSeconds: 1
    name: liveness
```

### HTTP based liveness probe

![](https://i.imgur.com/rFJSPue.png)