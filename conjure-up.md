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