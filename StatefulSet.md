Manages the deployment and **scaling of a set of Pods** , and provides **guarantees about the ordering and uniqueness of these Pods**.

Like a Deployment , a StatefulSet manages Pods that are based on an identical container spec. **Unlike a Deployment**, a StatefulSet **maintains a sticky identity for each of their Pods**. These pods are created from the same spec, but are not interchangeable: each has a **persistent identifier** that it maintains across any rescheduling.

A StatefulSet operates under the same pattern as any other Controller. You define your desired state in a StatefulSet object, and the StatefulSet controller makes any necessary updates to get there from the current state.

***

* Title:	StatefulSets - Kubernetes
  * Url:	https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/

A StatefulSet is a **group of pods treated as stateful units**, where each pod has **distinguishable network identity** and **always binds back to the same persistent storage on restart**. 

* Title:	Orchestrate CockroachDB in a Single Kubernetes Cluster | CockroachDB Docs
  * Url:	https://www.cockroachlabs.com/docs/stable/orchestrate-cockroachdb-with-kubernetes.html

This tutorial assumes that **dynamic volume provisioning is available**. When that is not the case, **persistent volume claims** need to be created manually.