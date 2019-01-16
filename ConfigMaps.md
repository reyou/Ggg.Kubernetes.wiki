### Two different ConfigMaps with the same name used in different environments

![](https://i.imgur.com/V8RTabR.png)

### Pod with env vars from all entries of a ConfigMap

![](https://i.imgur.com/4fa0fh3.png)

### Passing ConfigMap entries to a pod as files in a volume

![](https://i.imgur.com/wrfVMmZ.png)

***
Changes to a ConfigMap **will not** reflect directly in a Pod, however. For the changes to take effect, the Pod needs to be **restarted**.

![](https://i.imgur.com/mo6p9RT.png)

Using the following yaml, you map all ConfigMap values to environment variables inside a container.

```
envFrom:
- configMapRef:
    name: config-map-name
```

Using a ConfigMap, you can inject data in your application. This can be either **directories, files or literal values**.

* https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/  
```
$ kubectl get configmaps
$ kubectl describe configmap config-file
```
```
$ kubectl create configmap configuration --from-literal environment=development
$ kubectl get configmaps 
$ kubectl describe configmap configuration
```
ConfigMaps are useful for storing and sharing non-sensitive, unencrypted configuration information. **Sensitive information should be stored in a Secret instead**.

With a ConfigMap you can **separate configuration from your Pods**. This way, you can **prevent hardcoding configuration data**.

A ConfigMap is an object consisting of key-value pairs which can be injected into your application.

ConfigMaps are useful for storing and sharing **non-sensitive, unencrypted configuration information**. They can be exposed to a Pod as environment variables, or mounted as files.

