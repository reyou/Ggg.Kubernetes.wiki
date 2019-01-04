* Title:	Nodes - Kubernetes
  * Url:	https://kubernetes.io/docs/concepts/architecture/nodes/

Kubernetes creates a node object internally (the representation), and validates the node by health checking based on the **metadata.name** field. If the node is valid – that is, if all necessary services are running – it is eligible to run a pod. Otherwise, it is **ignored for any cluster activity** until it becomes valid.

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