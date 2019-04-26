### Frequently Used Commands

```
$ sudo kubectl drain k8s-linuxlite --force --delete-local-data
$ sudo kubectl cluster-info
$ sudo kubectl get nodes
$ sudo swapoff -a
$ sudo kubeadm reset
$ sudo kubeadm init
$ sudo minikube config set vm-driver none
$ sudo minikube delete -p minikube
$ sudo minikube status
$ sudo minikube start --vm-driver=none
$ sudo minikube dashboard
$ sudo minikube stop
$ sudo rm -rf  ~/.minikube
$ netstat -lnp | grep 6443
$ sudo kill 4366
$ sudo kill $(sudo lsof -t -i:6443)
```