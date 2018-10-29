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










