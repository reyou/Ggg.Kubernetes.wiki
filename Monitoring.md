How does one monitor apps running in Kubernetes? Luckily, the Kubelet itself
already contains an agent called **cAdvisor**, which performs the basic collection of
resource consumption data for both individual containers running on the node and
the node as a whole. Gathering those statistics centrally for the whole cluster requires
you to run an additional component called Heapster.
**Heapster runs as a pod on one of the nodes and is exposed through a regular**
**Kubernetes Service**, making it accessible at a stable IP address. It collects the data
from all cAdvisors in the cluster and exposes it in a single location. Figure 14.8
shows the flow of the metrics data from the pods, through cAdvisor and finally into
Heapster.

![](https://i.imgur.com/TzHUjYM.png)