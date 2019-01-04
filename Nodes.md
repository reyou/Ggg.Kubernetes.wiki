Here’s the architecture of a Kubernetes cluster without the cloud controller manager:

![](https://d33wubrfki0l68.cloudfront.net/e298a92e2454520dddefc3b4df28ad68f9b91c6f/70d52/images/docs/pre-ccm-arch.png)

to mark a node **unschedulable**, run this command:

```
$ kubectl cordon $NODENAME
```

* Title:	Nodes - Kubernetes
  * Url:	https://kubernetes.io/docs/concepts/architecture/nodes/

Kubernetes creates a node object internally (the representation), and validates the node by health checking based on the **metadata.name** field. If the node is valid – that is, if all necessary services are running – it is eligible to run a pod. Otherwise, it is **ignored for any cluster activity** until it becomes valid.

Currently, there are three components that interact with the Kubernetes node interface: **node controller, kubelet, and kubectl**.

```
{
  "kind": "Node",
  "apiVersion": "v1",
  "metadata": {
    "name": "10.240.79.157",
    "labels": {
      "name": "my-first-k8s-node"
    }
  }
}
```