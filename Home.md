# Welcome to the ResilientDB wiki!
This page will guide you through ResilientDB. This document is the one-stop location to know about the modules and implementations of ResilientDB without even going through the codebase. Enjoy!

For more information visit us at <a href='https://resilientdb.com/'>resilientdb.com</a>

### Contents
* Set up your environment
* Modules
  * Configuration Parameters
  * Key Exchange
  * Message Types
  * Client Queries (Requests)
  * Multi-Threaded Deep Pipelines
  * Input/Output Threads
  * Message Queues
  * Transaction Managers
  * Process Threads Queues
  * Batch Threads
  * Worker Thread
  * Execute Thread
  * Checkpoint Thread
* Roadmap and Current Status
* Future Work
* About us

***
### Set up your Environment
***
* In the `~/path-to-resilientDB` (directoty where ResilientDB is cloned), execute following bash command to untar the dependencies: <br> <br>
`cd deps && \ls | xargs -i tar -xvf {} && cd ..`
<br>
* In the `~/path-to-resilientDB` run `make` on the terminal to compile. Post compilation, <b>rundb</b> and <b>runcl</b> executables are available. 
* Here, <b>rundb</b> is used to initialize the backup replicas and the <b>runcl</b> executable is used to initialize the clients.

For first time users, we recommend trying ResilientDB with Docker containers. To run ResilientDB with Docker, the following dependencies must be installed:
* docker
* docker-compose

***
### Modules
***
Here we go over ResilientDB codebase and discuss different components of ResilientDB. As ResilientDB GitHub page provides different ways to compile and execute the code, we skip discussing those steps. 

Once you have compiled the code, you will see two executables rundb and runcl. The former executable is deployed at servers while the later is used to run the client code. The starting point for rundb is main.cpp which is located in the system directory. Similarly, the starting point for runcl is client_main.cpp. 

In the current version of ResilientDB, we follow the primary-backup model. In this model, one of the replicas is designated as the primary while others act as backups. We require clients to send their requests to the primary. When the primary replica receives a client request, it initiates consensus on that request. It is the task of the primary to run a consensus protocol (in our case PBFT) that ensures all the backups execute all the client requests in the same order. Further, we expect replicas to have consecutive identifiers starting from 0, that is, {0,1,2,3,….}.

#### Configuration Parameters

Prior to compiling ResilientDB code, each developer has to set system configuration in config.h file. A brief description of all the important parameters can be found in ResilientDB's README. A majority of these parameters are declared in system/global.h and initialized in system/global.cpp. Next, we discuss some of the parameters relevant for this post.
* **NODE_CNT** (relevant declaration g_node_cnt) is used to specify the number of replicas (or servers). As ResilientDB expects a BFT environment, this should be at least a multiple of 3f+1 where f is the maximum number of byzantine replicas we wish to allow in the system.
* **CLIENT_NODE_CNT** (relevant declaration g_client_node_cnt) is used to specify the number of clients. The minimum value for this parameter should be one.
* **BATCH_SIZE**  (relevant declaration g_batch_size) is used to specify the size of a batch of requests. In ResilientDB, we allow both clients and replicas to match their requests. We use batching to reduce the cost of consensus. Instead of performing consensus on a single request, the replicas reach consensus on a batch of requests. In the current version, the size of the batch should be at least 10. 
* **MAX_TXN_IN_FLIGHT**  (relevant declaration g_inflight_max) is used to specify the number of requests sent by a client before waiting to receive a response. In specific, this parameter can be used to simulate the behaviour of a large number of clients on a single machine. For example, if we have CLIENT_NODE_CNT = 1 and MAX_TXN_IN_FLIGHT = 1000, then this client will first send 1000 requests and then wait for a response for at least one of these requests. In other words, this parameter also specifies the maximum number of requests that will always be in-flight from the client.