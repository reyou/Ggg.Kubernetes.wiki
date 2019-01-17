### Using Secrets as Files from a Pod

```
apiVersion: v1
kind: Secret
metadata:
  name: mysecret
type: Opaque
stringData:
  config.yaml: |-
    apiUrl: "https://my.api.com/api/v1"
    username: {{username}}
    password: {{password}}
```
```
apiVersion: v1
kind: Pod
metadata:
  name: mypod
spec:
  containers:
    - name: mypod
      image: redis
      volumeMounts:
        - name: foo
          mountPath: "/etc/foo"
          readOnly: true
  volumes:
    - name: foo
      secret:
        secretName: mysecret
```

![](https://i.imgur.com/Hv2jm91.png)

![](https://i.imgur.com/DrDbHN7.png)

### Combining a ConfigMap and a Secret to run a pod
![](https://i.imgur.com/5qi6POq.png)

### YAML definition of the pod and mount the secret
![](https://i.imgur.com/s8bpkbU.png)
![](https://i.imgur.com/RbjpYsW.png)
***
Just like configmaps, secrets can be exposed as either environment variables or files.

To specify a regular environment variable, a deployment definition would contain the env key.

```
containers:
- name: envcontainer
  env:
  - name: VARIABLE
    value: value
```

To expose the value from a secret as an environment variable, you can refer to a key of a secretKeyRef instead of hardcoding the value.

```
containers:
- name: envcontainer
  env:
  - name: VARIABLE
    valueFrom:
    secretKeyRef:
      name: mysecretname
      key: keyfromsecret
```

### Sample (secret.yml)
```
---
apiVersion: v1
kind: Secret
metadata:
  name: mysecret
data:
  mysecret: CHANGEME
```

Note that when using a definition file, the values will already have to be base64 encoded

To encode a string as base64, run

```
$ echo -n "yourvalue" |base64
```

**The -n flag is important as it makes sure a newline isn't encoded along with your value**. Newlines in passwords can prevent applications from authenticating.

Like other resources, secrets can be defined using YAML or JSON files.

The command to create a secret from a definition file is the same as any other resource, namely

```
$ kubectl create -f yourdefinition.yml
```

In order to create a secret from a text file, you can run the following.
```
$ echo -n "yourvalue" > ./secret.txt
$ kubectl create secret generic secretname --from-file=./secret.txt
```
```
$ echo -n "MyPassword1!" > ./password.txt
$ kubectl create secret generic gggpassword --from-file=./password.txt
```
This creates a generic secret named secretname and automatically encodes the value as base64



Secrets are **resources containing keys with base64 encoded values**.
These values can be exposed to pods as environment variables or mounted as files.

* https://instruqt.com/public/tracks/secrets-in-kubernetes  

Secrets are a Kubernetes resource where you can store sensitive key value pairs. **These can be exposed to a pod as an environment variable or mounted as a file**, like **configmaps**, while obfuscating its contents within the cluster.

