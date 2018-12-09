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

Twelve-factor apps also **do not rely on the implicit existence of any system tools**. Examples include shelling out to ImageMagick or curl. While these tools may exist on many or even most systems, there is no guarantee that they will exist on all systems where the app may run in the future, or whether the version found on a future system will be compatible with the app. If the app needs to shell out to a system tool, that tool should be vendored into the app.

### III. Config
Store config in the environment.
Apps sometimes store config as constants in the code. **This is a violation of twelve-factor**, which requires strict separation of config from code. Config varies substantially across deploys, code does not.

A **litmus test** for whether an app has all config correctly factored out of the code is whether the codebase could be made open source at any moment, without compromising any credentials.

**The twelve-factor app stores config in environment variables** (often shortened to env vars or env). Env vars are easy to change between deploys without changing any code; unlike config files, there is little chance of them being checked into the code repo accidentally; and unlike custom config files, or other config mechanisms such as Java System Properties, they are a language- and OS-agnostic standard.

### IV. Backing services
Treat backing services as attached resources. 
A backing service is any service the app consumes over the network as part of its normal operation. **Examples include datastores (such as MySQL or CouchDB), messaging/queueing systems (such as RabbitMQ or Beanstalkd), SMTP services for outbound email (such as Postfix), and caching systems (such as Memcached)**.

Each distinct backing service is a resource. For example, a MySQL database is a resource; two MySQL databases (used for sharding at the application layer) qualify as two distinct resources. The twelve-factor app treats these databases as attached resources, which indicates their loose coupling to the deploy they are attached to.

![](https://12factor.net/images/attached-resources.png)

Resources can be attached to and detached from deploys at will. For example, if the app’s database is misbehaving due to a hardware issue, the app’s administrator might spin up a new database server restored from a recent backup. The current production database could be detached, and the new database attached – all without any code changes.

### V. Build, release, run
Strictly separate build and run stages

A codebase is transformed into a (**non-development**) deploy through three stages:

1. The **build stage** is a transform which converts a code repo into an **executable bundle known as a build**. Using a version of the code at a commit specified by the deployment process, the build stage fetches vendors dependencies and compiles binaries and assets.
1. The **release stage** takes the build produced by the build stage and combines it with the deploy’s current config. The resulting release contains both the build and the config and is ready for immediate execution in the execution environment.
1. The **run stage** (also known as “runtime”) runs the app in the execution environment, by launching some set of the app’s processes against a selected release.

The twelve-factor app uses strict separation between the build, release, and run stages. For example, it is impossible to make changes to the code at runtime, since there is no way to propagate those changes back to the build stage.

![](https://12factor.net/images/release.png)

### VI. Processes
Execute the app as one or more stateless processes
In the simplest case, the code is a stand-alone script, **the execution environment is a developer’s local laptop with an installed language runtime, and the process is launched via the command line (for example, python my_script.py).** On the other end of the spectrum, a production deploy of a sophisticated app may use many process types, instantiated into zero or more running processes.

Twelve-factor processes are **stateless and share-nothing**. Any data that needs to persist must be stored in a stateful backing service, typically a database.

The twelve-factor app **never assumes that anything cached in memory or on disk will be available on a future request or job – with many processes of each type running**, chances are high that a future request will be served by a different process.

Some web systems rely on “sticky sessions” – that is, caching user session data in memory of the app’s process and expecting future requests from the same visitor to be **routed to the same process**. **Sticky sessions are a violation of twelve-factor and should never be used or relied upon**. **Session state data is a good candidate** for a datastore that offers time-expiration, such as **Memcached or Redis**.

### VII. Port binding
Export services via port binding

**The twelve-factor app is completely self-contained and does not rely on runtime injection of a webserver into the execution environment to create a web-facing service**. The web app exports HTTP as a service by binding to a port, and listening to requests coming in on that port.

### VIII. Concurrency
Scale out via the process model

**In the twelve-factor app, processes are a first class citizen**. Processes in the twelve-factor app take strong cues from the unix process model for running service daemons. Using this model, the developer can architect their app to handle diverse workloads by assigning each type of work to a process type. For example, HTTP requests may be handled by a web process, and long-running background tasks handled by a worker process.

![](https://12factor.net/images/process-types.png)

### IX. Disposability
Maximize robustness with fast startup and graceful shutdown

The twelve-factor app’s processes are disposable, meaning **they can be started or stopped at a moment’s notice. This facilitates fast elastic scaling, rapid deployment of code or config changes, and robustness of production deploys**.

Processes **shut down** gracefully when they receive a **SIGTERM** signal from the process manager. For a web process, graceful shutdown is achieved by ceasing to listen on the service port (thereby refusing any new requests), allowing any current requests to finish, and then exiting. Implicit in this model is that HTTP requests are short (no more than a few seconds), or in the case of long polling, the client should seamlessly attempt to reconnect when the connection is lost.

https://www.gnu.org/software/libc/manual/html_node/Termination-Signals.html

Processes should also be **robust against sudden death**, in the case of a failure in the underlying hardware. While this is a much less common occurrence than a graceful shutdown with SIGTERM, it can still happen. **A recommended approach is use of a robust queueing backend**, such as Beanstalkd, that returns jobs to the queue when clients disconnect or time out. Either way, a twelve-factor app is architected to handle unexpected, non-graceful terminations. Crash-only design takes this concept to its logical conclusion.

### X. Dev/prod parity
Keep development, staging, and production as similar as possible

Historically, there have been substantial gaps between development (a developer making live edits to a local deploy of the app) and production (a running deploy of the app accessed by end users). These gaps manifest in three areas:

1. The time gap: A developer may work on code that takes days, weeks, or even months to go into production.
1. The personnel gap: Developers write code, ops engineers deploy it.
1. The tools gap: Developers may be using a stack like Nginx, SQLite, and OS X, while the production deploy uses Apache, MySQL, and Linux.

The twelve-factor app is designed for **continuous deployment by keeping the gap between development and production small**. Looking at the three gaps described above:

1. Make the **time gap small**: a developer may write code and have it deployed hours or even just minutes later.
1. Make the **personnel gap small**: developers who wrote code are closely involved in deploying it and watching its behavior in production.
1. Make the **tools gap small**: keep development and production as similar as possible.

**The twelve-factor developer resists the urge to use different backing services between development and production, even when adapters theoretically abstract away any differences in backing services**. Differences between backing services mean that tiny incompatibilities crop up, causing code that worked and passed tests in development or staging to fail in production. These types of errors create friction that disincentivizes continuous deployment. The cost of this friction and the subsequent dampening of continuous deployment is extremely high when considered in aggregate over the lifetime of an application.

### XI. Logs
Treat logs as event streams
Logs in their raw form are typically a text format with one event per line (though backtraces from exceptions may span multiple lines). Logs have no fixed beginning or end, but flow continuously as long as the app is operating.

A twelve-factor app **never concerns itself with routing or storage of its output stream**. It should not attempt to write to or manage logfiles. Instead, each running process writes its event stream, unbuffered, to stdout. During local development, the developer will view this stream in the foreground of their terminal to observe the app’s behavior.

The event stream for an app can be routed to a file, or watched via realtime tail in a terminal. **Most significantly, the stream can be sent to a log indexing and analysis system such as Splunk**, or a general-purpose data warehousing system such as Hadoop/Hive. These systems allow for great power and flexibility for introspecting an app’s behavior over time, including:

1. Finding specific events in the past.
1. Large-scale graphing of trends (such as requests per minute).
1. Active alerting according to user-defined heuristics (such as an alert when the quantity of errors per minute exceeds a certain threshold).

### XII. Admin processes
Run admin/management tasks as one-off processes

The **process formation** is the array of processes that are used to do the app’s regular business (such as handling web requests) as it runs. Separately, developers will often wish to do **one-off administrative or maintenance tasks** for the app, such as:

1. Running **database migrations** (e.g. manage.py migrate in Django, rake db:migrate in Rails).
1. Running a console (also known as a REPL shell) to **run arbitrary code or inspect the app’s models against the live database**. Most languages provide a REPL by running the interpreter without any arguments (e.g. python or perl) or in some cases have a separate command (e.g. irb for Ruby, rails console for Rails).
1. Running **one-time scripts committed into the app’s repo** (e.g. php scripts/fix_bad_records.php).
1. One-off admin processes should be run in an identical environment as the regular long-running processes of the app. They run against a release, using the same codebase and config as any process run against that release. **Admin code must ship with application code to avoid synchronization issues**.

