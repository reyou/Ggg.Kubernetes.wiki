* Title:	Jobs - Run to Completion - Kubernetes
  * Url:	https://kubernetes.io/docs/concepts/workloads/controllers/jobs-run-to-completion/

An entire Pod **can also fail**, for a number of reasons, such as when the pod is kicked off the node (node is upgraded, rebooted, deleted, etc.), or if a container of the Pod fails and the `.spec.template.spec.restartPolicy = "Never"`. 

When a Pod fails, then the Job controller starts a new Pod. Therefore, **your program needs to handle the case when it is restarted in a new pod**. In particular, it needs to handle **temporary files, locks, incomplete output and the like caused by previous runs**.

Note that even if you specify .spec.parallelism = 1 and .spec.completions = 1 and .spec.template.spec.restartPolicy = "Never", **the same program may sometimes be started twice**.

If you do specify `.spec.parallelism` and `.spec.completions` both greater than 1, then there may be multiple pods running at once. Therefore, **your pods must also be tolerant of concurrency**.

***
