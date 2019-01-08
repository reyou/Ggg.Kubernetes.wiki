Use a **DaemonSet** instead of a **ReplicaSet** for pods that provide a **machine-level function**, such as machine **monitoring or machine logging**. 

These pods have a lifetime that is tied to a machine lifetime: the pod **needs to be running on the machine before other pods start**, and are safe to terminate when the machine is otherwise ready to be rebooted/shutdown.