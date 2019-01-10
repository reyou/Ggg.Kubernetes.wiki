A Deployment’s rollout is **triggered if and only if the Deployment’s pod template** (that is, .spec.template) is changed, for example if the labels or container images of the template are updated. Other updates, such as scaling the Deployment, **do not trigger a rollout**.
***
You **should not manage ReplicaSets owned by a Deployment**. All the use cases should be covered by manipulating the Deployment object.

***

We **recommend using Deployments instead of directly using ReplicaSets**, unless you require custom update orchestration or don’t require updates at all.

This actually means that you may never need to manipulate ReplicaSet objects: use a Deployment instead, and define your application in the spec section.

***

* Title:	Kubernetes Deployment Builder
  * Url:	https://static.brandonpotter.com/kubernetes/DeploymentBuilder.html

### Create Deployment
One of the most common Kubernetes object is the **deployment object**. The deployment object defines the container spec required, along with the name and labels used by other parts of Kubernetes to discover and connect to the application.

**The manifests should be kept under source control and used to ensure that the configuration in production matches the configuration in source control**.
```
apiVersion: extensions/v1beta1
kind: Deployment
metadata:
  name: webapp1
spec:
  replicas: 1
  template:
    metadata:
      labels:
        app: webapp1
    spec:
      containers:
      - name: webapp1
        image: katacoda/docker-http-server:latest
        ports:
        - containerPort: 80
```

This is deployed to the cluster with the command 
```
$ kubectl create -f deployment.yaml
```
As it's a Deployment object, a list of all the deployed objects can be obtained via 
```
$ kubectl get deployment
```

Details of individual deployments can be outputted with 
```
$ kubectl describe deployment webapp1
```
### Service Definition

The Service selects all applications with the label **webapp1**. As multiple replicas, or instances, are deployed, they will be **automatically load balanced based on this common label**. The Service makes the application available via a **NodePort**.

```
apiVersion: v1
kind: Service
metadata:
  name: webapp1-svc
  labels:
    app: webapp1
spec:
  type: NodePort
  ports:
  - port: 80
    nodePort: 30080
  selector:
    app: webapp1
```
All Kubernetes objects are deployed in a consistent way using kubectl.

Deploy the Service with 
```
$ kubectl create -f service.yaml
```

As before, details of all the Service objects deployed with 
```
$ kubectl get svc

NAME          TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
kubernetes    ClusterIP   10.96.0.1      <none>        443/TCP        27m
webapp1-svc   NodePort    10.98.71.225   <none>        80:30080/TCP   3s
```

By describing the object it's possible to discover more details about the configuration 
```
$ kubectl describe svc webapp1-svc.

Name:                     webapp1-svc
Namespace:                default
Labels:                   app=webapp1
Annotations:              <none>
Selector:                 app=webapp1
Type:                     NodePort
IP:                       10.98.71.225
Port:                     <unset>  80/TCP
TargetPort:               80/TCP
NodePort:                 <unset>  30080/TCP
Endpoints:                172.18.0.4:80
Session Affinity:         None
External Traffic Policy:  Cluster
Events:                   <none>
```

```
$ curl host01:30080

<h1>This request was processed by host: webapp1-6c66d9cb4f-7md2k</h1>
```

### Scale Deployment

Update the `deployment.yaml` file to increase the number of instances running. For example, the file should look like this:
```
replicas: 4
```
Updates to existing definitions are applied using **kubectl apply**. To scale the number of replicas, deploy the updated YAML file using 

```
$ kubectl apply -f deployment.yaml
```

Instantly, the desired state of our cluster has been updated, viewable with 

```
$ kubectl get deployment

NAME      DESIRED   CURRENT   UP-TO-DATE   AVAILABLE   AGE
webapp1   4         4         4            4           9m
```

Additional Pods will be scheduled to match the request. 
```
$ kubectl get pods

NAME                       READY     STATUS    RESTARTS   AGE
webapp1-6c66d9cb4f-5fqqz   1/1       Running   0          12s
webapp1-6c66d9cb4f-7md2k   1/1       Running   0          9m
webapp1-6c66d9cb4f-qckkk   1/1       Running   0          12s
webapp1-6c66d9cb4f-z2m5h   1/1       Running   0          12s
```

As all the Pods have the same label selector, **they'll be load balanced behind the Service NodePort deployed**.

Issuing requests to the port will result in different containers processing the request 
```
$ curl host01:30080
<h1>This request was processed by host: webapp1-6c66d9cb4f-5fqqz</h1>

$ curl host01:30080
<h1>This request was processed by host: webapp1-6c66d9cb4f-z2m5h</h1>
```

### Examples

#### example
```
apiVersion: apps/v1 # for versions before 1.9.0 use apps/v1beta2
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  selector:
    matchLabels:
      app: nginx
  replicas: 2 # tells deployment to run 2 pods matching the template
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.7.9
        ports:
        - containerPort: 80
```
