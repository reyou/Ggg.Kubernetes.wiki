### The complete picture of dynamic provisioning of PersistentVolumes

![](https://i.imgur.com/IdHRvrQ.png)

### Local Persistent Volumes
* Title:	Local Persistent Volumes for Kubernetes Goes Beta - Kubernetes
  * Url:	https://kubernetes.io/blog/2018/04/13/local-persistent-volumes-beta/
  * Url: https://github.com/reyou/Ggg.Kubernetes/tree/master/apps/app-docs/kubernetes.io/blog/local-persistent-volumes-beta

![](https://i.imgur.com/IWZa4Ra.png)
![](https://i.imgur.com/7sYhbCt.png)

***

### Standard/Default Storage Class
* Title:	Dynamic Provisioning and Storage Classes in Kubernetes - Kubernetes
  * Url:	https://kubernetes.io/blog/2017/03/dynamic-provisioning-and-storage-classes-kubernetes/

```
kind: PersistentVolume
apiVersion: v1
metadata:
  name: pv1
  labels:
    type: local
spec:
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: "/home/shipahi/Documents/microk8s/persistent/"
```
```
kind: StorageClass
apiVersion: storage.k8s.io/v1
metadata:
  name: standard
  annotations:
    storageclass.beta.kubernetes.io/is-default-class: "true"
provisioner: kubernetes.io/gce-pd
parameters:
  type: pd-standard
```


***

* Title:	Chapter 2. Get Started Provisioning Storage in Kubernetes - Red Hat Customer Portal
  * Url:	https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux_atomic_host/7/html/getting_started_with_kubernetes/get_started_provisioning_storage_in_kubernetes

![](https://i.imgur.com/m5QZDX3.png)
![](https://i.imgur.com/JM9fYol.png)
![](https://i.imgur.com/LRqQ5xD.png)

***

Some examples of Volumes are:

* emptyDir - just an empty directory
* azureDisk - a disk on Microsoft Azure
* hostPath - a directory that lives on the node itself
* nfs - an exported NFS share

but there are many more. 
Take a look here.  
https://kubernetes.io/docs/concepts/storage/volumes/#types-of-volumes

