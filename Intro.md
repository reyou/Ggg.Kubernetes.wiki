***
* https://blog.alexellis.io/kubernetes-in-10-minutes/

Install Docker:

```
$ sudo apt-get update \
  && sudo apt-get install -qy docker.io
```

Install Kubernetes apt repo:

```
$ sudo apt-get update \
  && sudo apt-get install -y apt-transport-https \
  && curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -  
```
  
update your packages:

```
$ sudo apt-get update
```

**kubelet**: responsible for running containers on your hosts.   
**kubeadm**: utility to configure the various components that make up a working cluster.    
**kubernetes-cni**: represents the networking components.  

* https://github.com/kubernetes/kubernetes/issues/59959

```
$ sudo vi /etc/apt/sources.list.d/kubernetes.list
```
Once you have some of these programs installed, you have to copy
`deb http://apt.kubernetes.io/ kubernetes-xenial main` and paste into kubernetes.list and make an update of Ubuntu repositories:

to save and quit from `vim`, hit `CTRL + C` and, type `:wq!` and press `ENTER`.

![](https://i.imgur.com/nmU6rTi.png)
![](https://i.imgur.com/94ummRo.png)

Install kubelet, kubeadm and kubernetes-cni:

```
$ sudo apt-get update \
  && sudo apt-get install -y \
  kubelet \
  kubeadm \
  kubernetes-cni
```

Initialize your cluster with `kubeadm`

> kubeadm aims to create a secure cluster out of the box via mechanisms such as RBAC.

**RBAC**: In computer systems security, role-based access control (RBAC) is an approach to restricting system access to authorized users. It is used by the majority of enterprises with more than 500 employees, and can implement mandatory access control (MAC) or discretionary access control (DAC).


***










