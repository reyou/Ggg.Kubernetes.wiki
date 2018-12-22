* Title:	containers - What's the difference between ClusterIP, NodePort and LoadBalancer service types in Kubernetes? - Stack Overflow
  * Url:	https://stackoverflow.com/questions/41509439/whats-the-difference-between-clusterip-nodeport-and-loadbalancer-service-types

A cluster IP is the virtual IP that represents your clustered service. **Typically this is the IP assigned** to your clustered service on your **load balancer**.

***

Kubernetes have advanced networking capabilities that allow **Pods and Services to communicate** inside the cluster's network and externally.

In this scenario, you will learn the following types of Kubernetes services.

1. Cluster IP
1. Target Ports
1. NodePort
1. External IPs
1. Load Balancer

Kubernetes Services are an abstract that defines a policy and approach on how to access a set of Pods. The set of Pods accessed via a Service is based on a Label Selector.

