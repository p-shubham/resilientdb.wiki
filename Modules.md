Here we go over ResilientDB codebase and discuss different components of ResilientDB. As ResilientDB GitHub page provides different ways to compile and execute the code, we skip discussing those steps. 

Once you have compiled the code, you will see two executables rundb and runcl. The former executable is deployed at servers while the later is used to run the client code. The starting point for rundb is main.cpp which is located in the system directory. Similarly, the starting point for runcl is client_main.cpp. 

In the current version of ResilientDB, we follow the primary-backup model. In this model, one of the replicas is designated as the primary while others act as backups. We require clients to send their requests to the primary. When the primary replica receives a client request, it initiates consensus on that request. It is the task of the primary to run a consensus protocol (in our case PBFT) that ensures all the backups execute all the client requests in the same order. Further, we expect replicas to have consecutive identifiers starting from 0, that is, {0,1,2,3,….}.

#### Configuration Parameters

Prior to compiling ResilientDB code, each developer has to set system configuration in config.h file. A brief description of all the important parameters can be found in ResilientDB's README. A majority of these parameters are declared in system/global.h and initialized in system/global.cpp. Next, we discuss some of the parameters relevant for this post.
* **NODE_CNT** (relevant declaration g_node_cnt) is used to specify the number of replicas (or servers). As ResilientDB expects a BFT environment, this should be at least a multiple of 3f+1 where f is the maximum number of byzantine replicas we wish to allow in the system.
* **CLIENT_NODE_CNT** (relevant declaration g_client_node_cnt) is used to specify the number of clients. The minimum value for this parameter should be one.
* **BATCH_SIZE**  (relevant declaration g_batch_size) is used to specify the size of a batch of requests. In ResilientDB, we allow both clients and replicas to match their requests. We use batching to reduce the cost of consensus. Instead of performing consensus on a single request, the replicas reach consensus on a batch of requests. In the current version, the size of the batch should be at least 10. 
* **MAX_TXN_IN_FLIGHT**  (relevant declaration g_inflight_max) is used to specify the number of requests sent by a client before waiting to receive a response. In specific, this parameter can be used to simulate the behaviour of a large number of clients on a single machine. For example, if we have CLIENT_NODE_CNT = 1 and MAX_TXN_IN_FLIGHT = 1000, then this client will first send 1000 requests and then wait for a response for at least one of these requests. In other words, this parameter also specifies the maximum number of requests that will always be in-flight from the client.
config.h also includes parameters that state the time to warmup (WARMUP_TIMER) and run (DONE_TIMER) the system. During the warmup, the system runs normally, that is, clients send their requests and replicas process those requests. However, no statistics are collected. One the warmup finishes, we start collecting the statistics for the time specified by DONE_TIMER. The value for these timers can be changed as per the requirement. In specific, there are several places in the codebase where we use the following check:<br>
`while(!simulation->is_done())`<br>
This condition only checks if the time specified by the DONE_TIMER has not expired. When the timer expires, then a summary of the results is outputted on the terminal. Note that ResilientDB provides summaries for each client and replica. At replicas, this summary includes a variable tput, which specifies the throughput - transactions executed per second at this replica. There are several other interesting variables in the summary. For more information on these variables have a look at statistics/stats.h.
![ResilientDB](https://gupta-suyash.github.io/blogs/resilientdb.png)

#### Key Exchange

Once the executables are deployed at replicas and clients, they initialize necessary variables (in main.cpp). Next, we initiate the process of key generation and exchange. In ResilientDB, we provide support for both asymmetric and symmetric cryptographic signatures. We have employed <a href = "https://www.cryptopp.com/">Crypto++</a> libraries for providing different signature schemes. The configuration file enlists various supported signature schemes. In main.cpp (or client_main.cpp), each replica (or client) generates a signature for itself. Each replica uses the send_key() function (in system/worker_thread.cpp) to send its keys to other replicas and clients. Further, once a replica receives a key from any other replica or client, it stores it through the process_key_exchange() function in system/worker_thread.cpp. 

In ResilientDB, we force clients to delay sending their requests until the end of this key exchange process. In specific, we require each replica to send a notification (message) to all the clients once it has received keys from all the other replicas and clients.

#### Message Types

In ResilientDB, communication among replicas and clients occurs through messages. In fact message is such a core entity that we provide a separate Message class, in file transport/message.h, to create and define new message types. This base class includes several fields and functions that helps exchange information among replicas and clients. Any new message type that you want to declare should typically inherit this base class. Further, in file system/global.h, we include an enum RemReqType that eases identifying the type of message. Hence, each new message should have an entry in this enum. 

#### Client Queries (Requests)

In ResilientDB, after successful key exchange, clients create and send their requests. To reduce the cost of consensus, we require clients to batch their queries in a single request of type ClientQueryBatch. We allow clients to send two different types of queries:
* Clients can generate a YCSB query of type YCSBClientQueryMessage. We provide several configuration parameters that can be used to modify the characteristics of the YCSB query.
* Clients can generate inputs for a Banking application. Our ResilientDB is already loaded with Smart Contracts for a Banking, which allow a client to transfer, deposit or withdraw some amount. The details of these smart contracts can be found in smart_contracts/smart_contract.h.
At each client, there is a Client Thread that creates a request of type ClientQueryBatch and adds a batch of queries (BATCH_SIZE) to that request. Next, this request is sent to the primary replica. This functionality can be found in the file system/client_thread.cpp. 
![Threads](https://gupta-suyash.github.io/blogs/pipeline.png)

#### Multi-Threaded Deep Pipelines

In ResilientDB, to achieve high performance, we have employed a multi-threaded architecture. Further, we pipeline the tasks among the threads to allow multiple client transactions to be processed in parallel. In the current version of ResilientDB, we allow six distinct types of threads at the replicas and three different types of threads at clients. The count for each of these threads is specified in the file config.h.

Following are the different types of threads at a replica.
* Input Thread (specified as REM_THREAD_CNT) fetches messages from the network and enqueues in the queue of other threads. 
* Output Thread (specified as SEND_THREAD_CNT) dequeues a message from its queue and places it on the network.
* Process Threads (specified as THREAD_CNT) run the BFT protocol, process different incoming messages, execute the transactions and sign the outgoing messages. As process threads performs several tasks, we sub-divide them into several types: Worker thread, Batch threads, Execute thread and Checkpoint thread. The total number of process threads (declared as g_thread_cnt) depends on the threads of each type. The function get_thd_id() (declared in file system/thread.h) can be used to fetch the identifier for different threads.