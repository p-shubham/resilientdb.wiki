# Welcome to the ResilientDB wiki!
This page will guide you through ResilientDB. This document is the one-stop location to know about the modules of ResilientDB without even going through the codebase. Enjoy!

For more information visit us at <a href='https://resilientdb.com/'>resilientdb.com</a>

### Contents
* [Set up your Environment](https://github.com/p-shubham/resilientdb/wiki#set-up-your-environment)
* Modules
  * [Configuration Parameters](https://github.com/p-shubham/resilientdb/wiki/Configuration-Parameters)
  * [Key Exchange](https://github.com/p-shubham/resilientdb/wiki/Key-Exchange)
  * [Message Types](https://github.com/p-shubham/resilientdb/wiki/Message-Types)
  * [Client Queries (Requests)](https://github.com/p-shubham/resilientdb/wiki/Client-Queries)
  * [Multi-Threaded Deep Pipelines](https://github.com/p-shubham/resilientdb/wiki/Multi-Threaded-Deep-Pipelines)
  * [Input/Output Threads](https://github.com/p-shubham/resilientdb/wiki/I-O-Threads)
  * [Message Queues](https://github.com/p-shubham/resilientdb/wiki/Message-Queues)
  * [Transaction Managers](https://github.com/p-shubham/resilientdb/wiki/Transaction-Managers)
  * [Process Thread Queues](https://github.com/p-shubham/resilientdb/wiki/Process-Thread-Queues)
  * [Batch Threads](https://github.com/p-shubham/resilientdb/wiki/Batch-Threads)
  * [Worker Thread](https://github.com/p-shubham/resilientdb/wiki/Worker-Thread)
  * [Execute Thread](https://github.com/p-shubham/resilientdb/wiki/Execute-Thread)
  * [Checkpoint Thread](https://github.com/p-shubham/resilientdb/wiki/Checkpoint-Thread)
* About us

***
### Set up your Environment
***
* In the `~/path-to-resilientDB` (directoty where ResilientDB is cloned), execute following bash command to untar the dependencies: <br> <br>
`cd deps && \ls | xargs -i tar -xvf {} && cd ..`
* In the `~/path-to-resilientDB` run `make` on the terminal to compile. Post compilation, <b>rundb</b> and <b>runcl</b> executables are available. 
* Here, <b>rundb</b> is used to initialize the backup replicas and the <b>runcl</b> executable is used to initialize the clients.

For first time users, we recommend trying ResilientDB with Docker containers. To run ResilientDB with Docker, the following dependencies must be installed:
* docker
* docker-compose