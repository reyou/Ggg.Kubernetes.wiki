### web-based dashboard
Kubernetes has a web-based dashboard UI giving visibility into the Kubernetes cluster.

Deploy the dashboard yaml with the command 

```
$ kubectl apply -f dashboard.yaml
```

The dashboard is deployed into the kube-system namespace. View the status of the deployment with 

```
$ kubectl get pods -n kube-system
```
***

**Using Kubectl, it's possible to deploy pods**. Commands are always issued for the Master with each node only responsible for executing the workloads.

The command below create a Pod based on the Docker Image katacoda/docker-http-server.

```
$ kubectl run http --image=katacoda/docker-http-server:latest --replicas=1
```

The status of the Pod creation can be viewed using 

```
$ kubectl get pods

NAME                    READY     STATUS              RESTARTS   AGE
http-78d6f56d77-9qkpq   0/1       ContainerCreating   0          2s
```

Once running, you can see the Docker Container running on the node.
```
$ docker ps | grep docker-http-server

dc91163fd17e        katacoda/docker-http-server@sha256:76dc8a47fd019f80f2a3163aba789faf55b41b2fb06397653610c754cb12d3ee "/app"                   25 seconds ago      Up 24 seconds                           k8s_http_http-78d6f56d77-9qkpq_default_bb142f0a-0490-11e9-b364-0242ac11000b_0
```

*** 

**The Container Network Interface** (CNI) defines **how the different nodes and their workloads should communicate**. 
* https://kubernetes.io/docs/admin/addons/

This can be deployed using kubectl apply.

```
$ kubectl apply -f /opt/weave-kube
```

Weave will now deploy as a series of Pods on the cluster. The status of this can be viewed using the command 
```
$ kubectl get pod -n kube-system

NAME                             READY     STATUS    RESTARTS   AGE
coredns-78fcdf6894-gkxzx         0/1       Pending   0          16m
coredns-78fcdf6894-s86xs         0/1       Pending   0          16m
etcd-master                      1/1       Running   0          6m
kube-apiserver-master            1/1       Running   0          6m
kube-controller-manager-master   1/1       Running   0          6m
kube-proxy-5xgw4                 1/1       Running   0          16m
kube-proxy-7cvxv                 1/1       Running   0          6m
kube-scheduler-master            1/1       Running   1          6m
weave-net-8nqkl                  2/2       Running   0          2s
weave-net-jnw5v                  2/2       Running   0          2s
```
When installing Weave on your cluster, visit https://www.weave.works/docs/net/latest/kube-addon/ for details.

***

The Kubernetes CLI, known as kubectl, can now use the configuration to access the cluster. For example, the command below will return the two nodes in our cluster.
At this point, the Nodes will not be ready.

This is because the **Container Network Interface has not been deployed**.
```
$ kubectl get nodes

NAME      STATUS     ROLES     AGE       VERSION
master    NotReady   master    14m       v1.11.3
node01    NotReady   <none>    3m        v1.11.3
```

On the second node, run the command to join the cluster providing the IP address of the Master node.
The `--discovery-token-unsafe-skip-ca-verification` tag is used to bypass the Discovery Token verification.   
As this token is generated dynamically, we couldn't include it within the steps. When **in production**, **use the token provided by** `kubeadm init`.
```
$ kubeadm join --discovery-token-unsafe-skip-ca-verification --token=102952.1a7dd4cc8d1f4cc5 172.17.0.11:6443

[preflight] running pre-flight checks
        [WARNING RequiredIPVSKernelModulesAvailable]: the IPVS proxier will not be used, because the following required kernel modules are not loaded: [ip_vs ip_vs_rr ip_vs_wrr ip_vs_sh] or no builtin kernel ipvs support: map[ip_vs:{} ip_vs_rr:{} ip_vs_wrr:{} ip_vs_sh:{} nf_conntrack_ipv4:{}]
you can solve this problem with following methods:
 1. Run 'modprobe -- ' to load missing kernel modules;
2. Provide the missing builtin kernel ipvs support

I1220 19:43:44.840534    5520 kernel_validator.go:81] Validating kernel version
I1220 19:43:44.840975    5520 kernel_validator.go:96] Validating kernel config
[discovery] Trying to connect to API Server "172.17.0.11:6443"
[discovery] Created cluster-info discovery client, requesting info from "https://172.17.0.11:6443"
[discovery] Cluster info signature and contents are valid and no TLS pinning was specified, will use API Server "172.17.0.11:6443"
[discovery] Successfully established connection with API Server "172.17.0.11:6443"
[kubelet] Downloading configuration for the kubelet from the "kubelet-config-1.11" ConfigMap in the kube-system namespace
[kubelet] Writing kubelet configuration to file "/var/lib/kubelet/config.yaml"
[kubelet] Writing kubelet environment file with flags to file "/var/lib/kubelet/kubeadm-flags.env"
[preflight] Activating the kubelet service
[tlsbootstrap] Waiting for the kubelet to perform the TLS Bootstrap...
[patchnode] Uploading the CRI Socket information "/var/run/dockershim.sock" to the Node API object "node01" as an annotation

This node has joined the cluster:
* Certificate signing request was sent to master and a response
  was received.
* The Kubelet was informed of the new secure connection details.

Run 'kubectl get nodes' on the master to see this node join the cluster.
```

Once the Master has initialised, additional nodes can join the cluster as long as they have the correct token. The tokens can be managed via kubeadm token, for example kubeadm token list.

```
$ kubeadm token list

TOKEN                     TTL       EXPIRES                USAGES                   DESCRIPTION                      EXTRA GROUPS
102952.1a7dd4cc8d1f4cc5   23h       2018-12-21T19:33:18Z   authentication,signing   The default bootstrap token generated by 'kubeadm init'.   system:bootstrappers:kubeadm:default-node-token
```

The command below will initialise the cluster with a known token to simplify the following steps.
In production, **it's recommend to exclude the token causing kubeadm to generate one on your behalf**.
```
$ kubeadm init --token=102952.1a7dd4cc8d1f4cc5 --kubernetes-version $(kubeadm version -o short)
```

Kubeadm **solves the problem of handling TLS encryption configuration**, deploying the core Kubernetes components and ensuring that additional nodes can easily join the cluster. The resulting cluster is secured out of the box via mechanisms such as **RBAC**.

* Title:	Role-based access control - Wikipedia
  * Url:	https://en.wikipedia.org/wiki/Role-based_access_control

***
* Creating a single master cluster with kubeadm
  * https://kubernetes.io/docs/setup/independent/create-cluster-kubeadm/
***
kubeadm is a convenience utility to configure the various components that make up a working cluster.

kubeadm helps you bootstrap a **minimum viable Kubernetes cluster that conforms to best practices**. With kubeadm, your cluster should pass Kubernetes Conformance tests. Kubeadm also supports other cluster lifecycle functions, such as upgrades, downgrade, and managing bootstrap tokens.
***
```
kubeadm: easily bootstrap a secure Kubernetes cluster.

    ┌──────────────────────────────────────────────────────────┐
    │ KUBEADM IS CURRENTLY IN BETA                             │
    │                                                          │
    │ But please, try it out and give us feedback at:          │
    │ https://github.com/kubernetes/kubeadm/issues             │
    │ and at-mention @kubernetes/sig-cluster-lifecycle-bugs    │
    │ or @kubernetes/sig-cluster-lifecycle-feature-requests    │
    └──────────────────────────────────────────────────────────┘

Example usage:

    Create a two-machine cluster with one master (which controls the cluster),
    and one node (where your workloads, like Pods and Deployments run).

    ┌──────────────────────────────────────────────────────────┐
    │ On the first machine:                                    │
    ├──────────────────────────────────────────────────────────┤
    │ master# kubeadm init                                     │
    └──────────────────────────────────────────────────────────┘

    ┌──────────────────────────────────────────────────────────┐
    │ On the second machine:                                   │
    ├──────────────────────────────────────────────────────────┤
    │ node# kubeadm join <arguments-returned-from-init>        │
    └──────────────────────────────────────────────────────────┘

    You can then repeat the second step on as many other machines as you like.

Usage:
  kubeadm [command]

Available Commands:
  alpha       Experimental sub-commands not yet fully functional.
  completion  Output shell completion code for the specified shell (bash or zsh).
  config      Manage configuration for a kubeadm cluster persisted in a ConfigMap in the cluster.
  help        Help about any command
  init        Run this command in order to set up the Kubernetes master.
  join        Run this on any machine you wish to join an existing cluster
  reset       Run this to revert any changes made to this host by 'kubeadm init' or 'kubeadm join'.
  token       Manage bootstrap tokens.
  upgrade     Upgrade your cluster smoothly to a newer version with this command.
  version     Print the version of kubeadm

Flags:
  -h, --help            help for kubeadm
      --rootfs string   [EXPERIMENTAL] The path to the 'real' host root filesystem.
  -v, --v Level         log level for V logs

Use "kubeadm [command] --help" for more information about a command.
```
***