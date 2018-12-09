* https://12factor.net/

### I. Codebase
One codebase tracked in revision control, many deploys.
A codebase is any single repo (in a centralized revision control system like Subversion), or any set of repos who share a root commit (in a decentralized revision control system like Git).

There is always a one-to-one correlation between the codebase and the app:

1. **If there are multiple codebases, it’s not an app – it’s a distributed system**. Each component in a distributed system is an app, and each can individually comply with twelve-factor.
1. **Multiple apps sharing the same code is a violation of twelve-factor**. The solution here is to factor shared code into libraries which can be included through the **dependency manager**.

![](https://12factor.net/images/codebase-deploys.png)

### II. Dependencies
Explicitly declare and isolate dependencies.

For example, in Python there are two separate tools for these steps – **Pip** is used for **declaration** and **Virtualenv** for **isolation**. **Dependency declaration and isolation must always be used together** – only one or the other is not sufficient to satisfy twelve-factor.

### III. Config
Store config in the environment
### IV. Backing services
Treat backing services as attached resources
### V. Build, release, run
Strictly separate build and run stages
### VI. Processes
Execute the app as one or more stateless processes
### VII. Port binding
Export services via port binding
### VIII. Concurrency
Scale out via the process model
### IX. Disposability
Maximize robustness with fast startup and graceful shutdown
### X. Dev/prod parity
Keep development, staging, and production as similar as possible
### XI. Logs
Treat logs as event streams
### XII. Admin processes
Run admin/management tasks as one-off processes