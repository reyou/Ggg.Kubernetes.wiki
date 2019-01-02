### Creating a kubeconfig file for a self-hosted Kubernetes cluster

* https://github.com/reyou/Ggg.Kubernetes/tree/master/apps/app-web/docs.shippable.com/deploy/tutorial/create-kubeconfig-for-self-hosted-kubernetes-cluster

### Web UI (Dashboard) - Kubernetes
 * Url:	https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/

```
$ microk8s.kubectl create -f https://raw.githubusercontent.com/kubernetes/dashboard/master/aio/deploy/recommended/kubernetes-dashboard.yaml

url: https://10.152.183.80/#!/login
```

* Title:	DNS is crashlooping · Issue #67 · ubuntu/microk8s
  * Url:	https://github.com/ubuntu/microk8s/issues/67

```
$ sudo ufw allow in on cbr0 && sudo ufw allow out on cbr0
```

* Title:	Creating sample user · kubernetes/dashboard Wiki
  * Url:	https://github.com/kubernetes/dashboard/wiki/Creating-sample-user

Now we need to find token we can use to log in. Execute following command:

```
$ microk8s.kubectl apply -f dashboard-adminuser.yaml
$ microk8s.kubectl -n kube-system describe secret $(kubectl -n kube-system get secret | grep admin-user | awk '{print $1}')
```


***

* Title:	ubuntu/microk8s: A kubernetes cluster in a snap
  * Url:	https://github.com/ubuntu/microk8s

* Title:	Local Kubernetes for Linux – MiniKube vs MicroK8s - Codefresh
  * Url:	https://codefresh.io/kubernetes-tutorial/local-kubernetes-linux-minikube-vs-microk8s/

### $ microk8s.kubectl

```
$ microk8s.kubectl get all
$ microk8s.kubectl get all --all-namespaces
$ microk8s.enable dns dashboard
```

***

* https://conjure-up.io/
* https://docs.conjure-up.io/devel/en/user-manual#users-of-lxd

### Setup
https://conjure-up.io/

```
$ sudo apt update
$ sudo apt upgrade
$ sudo apt install snapd
$ sudo snap install conjure-up --classic
```

* Title:	conjure-up | User manual | Conjure-up documentation
  * Url:	https://docs.conjure-up.io/stable/en/user-manual?_ga=2.26057343.373088819.1545669806-1873616053.1545669806#users-of-lxd

```
$ sudo snap install lxd
$ sudo usermod -a -G lxd $USER
$ newgrp lxd
```

This only allows the current shell to have access to the lxd group. 
The **recommended way is to completely logout of your system so that the lxd group can be properly applied**.

By default, Ubuntu Server has the lxd group associated with your default $USER. To verify, run the following:

```
$ id

uid=1000(ubuntu) gid=1000(ubuntu) groups=1000(ubuntu),4(adm),27(sudo),129(lxd)
```

## How to fix lxd ‘Failed container creation: No storage pool found. Please create a new storage pool.’ – TechOverflow
Url:	https://techoverflow.net/2018/05/03/how-to-fix-lxd-failed-container-creation-no-storage-pool-found-please-create-a-new-storage-pool/

You need to initialize lxd before using it:

```
$ lxd init

config: {}
networks:
- config:
    ipv4.address: auto
    ipv6.address: auto
  description: ""
  managed: false
  name: lxdbr1
  type: ""
storage_pools:
- config:
    size: 29GB
  description: ""
  name: default
  driver: zfs
profiles:
- config: {}
  description: ""
  devices:
    eth0:
      name: eth0
      nictype: bridged
      parent: lxdbr1
      type: nic
    root:
      path: /
      pool: default
      type: disk
  name: default
cluster: null
```

At least one storage pool must be created and the default profile be set to use that storage device:

```
$ /snap/bin/lxc storage list
$ /snap/bin/lxc storage show default
```

For localhost deployments, LXD must have a network bridge defined:

```
$ /snap/bin/lxc network create lxdbr0 ipv4.address=auto ipv4.nat=true ipv6.address=none ipv6.nat=false
```

To verify that a bridge is configured properly you will need to inspect the config:

```
$ /snap/bin/lxc network show lxdbr0

config:
  ipv4.address: 10.229.164.1/24
  ipv4.nat: "true"
  ipv6.address: none
  ipv6.nat: "false"
description: ""
name: lxdbr0
type: bridge
used_by: []
managed: true
status: Created
locations:
- none
```

You will also want to make sure that the LXD default profile is set to use lxdbr0 as its bridge:

```
$ /snap/bin/lxc profile show default

config: {}
description: Default LXD profile
devices:
  eth0:
    name: eth0
    nictype: bridged
    parent: lxdbr1
    type: nic
  root:
    path: /
    pool: default
    type: disk
name: default
used_by: []
```

### Verify container creation and network accessibility
```
$ lxc launch ubuntu:16.04 u1
$ lxc exec u1 ping ubuntu.com
```

Once satisfied your container can reach out to the internet, 
you can stop and remove that container:

```
$ lxc stop u1
$ lxc delete u1
```

#

### Deploy Kubernetes / Summon a Spell
To deploy solutions such as Kubernetes you will summon a spell:

```
$ conjure-up kubernetes
```

To see a list of all available spells run:

```
$ conjure-up
```

***

![](https://i.imgur.com/LzQobPu.png)

![](https://i.imgur.com/5m478gG.png)

***

### $ microk8s.kubectl --help

```
$ microk8s.kubectl --help

kubectl controls the Kubernetes cluster manager.

Find more information at: https://kubernetes.io/docs/reference/kubectl/overview/

Basic Commands (Beginner):
  create         Create a resource from a file or from stdin.
  expose         Take a replication controller, service, deployment or pod and expose it as a new Kubernetes Service
  run            Run a particular image on the cluster
  set            Set specific features on objects

Basic Commands (Intermediate):
  explain        Documentation of resources
  get            Display one or many resources
  edit           Edit a resource on the server
  delete         Delete resources by filenames, stdin, resources and names, or by resources and label selector

Deploy Commands:
  rollout        Manage the rollout of a resource
  scale          Set a new size for a Deployment, ReplicaSet, Replication Controller, or Job
  autoscale      Auto-scale a Deployment, ReplicaSet, or ReplicationController

Cluster Management Commands:
  certificate    Modify certificate resources.
  cluster-info   Display cluster info
  top            Display Resource (CPU/Memory/Storage) usage.
  cordon         Mark node as unschedulable
  uncordon       Mark node as schedulable
  drain          Drain node in preparation for maintenance
  taint          Update the taints on one or more nodes

Troubleshooting and Debugging Commands:
  describe       Show details of a specific resource or group of resources
  logs           Print the logs for a container in a pod
  attach         Attach to a running container
  exec           Execute a command in a container
  port-forward   Forward one or more local ports to a pod
  proxy          Run a proxy to the Kubernetes API server
  cp             Copy files and directories to and from containers.
  auth           Inspect authorization

Advanced Commands:
  diff           Diff live version against would-be applied version
  apply          Apply a configuration to a resource by filename or stdin
  patch          Update field(s) of a resource using strategic merge patch
  replace        Replace a resource by filename or stdin
  wait           Experimental: Wait for a specific condition on one or many resources.
  convert        Convert config files between different API versions

Settings Commands:
  label          Update the labels on a resource
  annotate       Update the annotations on a resource
  completion     Output shell completion code for the specified shell (bash or zsh)

Other Commands:
  api-resources  Print the supported API resources on the server
  api-versions   Print the supported API versions on the server, in the form of "group/version"
  config         Modify kubeconfig files
  plugin         Provides utilities for interacting with plugins.
  version        Print the client and server version information

Usage:
  kubectl [flags] [options]

Use "kubectl <command> --help" for more information about a given command.
Use "kubectl options" for a list of global command-line options (applies to all commands).
 root  …  stateless-application  guestbook  intro 
```
