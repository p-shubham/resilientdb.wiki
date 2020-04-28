
#### Multi-Threaded Deep Pipelines

In ResilientDB, to achieve high performance, we have employed a multi-threaded architecture. Further, we pipeline the tasks among the threads to allow multiple client transactions to be processed in parallel. In the current version of ResilientDB, we allow six distinct types of threads at the replicas and three different types of threads at clients. The count for each of these threads is specified in the file config.h.

Following are the different types of threads at a replica.
* Input Thread (specified as REM_THREAD_CNT) fetches messages from the network and enqueues in the queue of other threads. 
* Output Thread (specified as SEND_THREAD_CNT) dequeues a message from its queue and places it on the network.
* Process Threads (specified as THREAD_CNT) run the BFT protocol, process different incoming messages, execute the transactions and sign the outgoing messages. As process threads performs several tasks, we sub-divide them into several types: Worker thread, Batch threads, Execute thread and Checkpoint thread. The total number of process threads (declared as g_thread_cnt) depends on the threads of each type. The function get_thd_id() (declared in file system/thread.h) can be used to fetch the identifier for different threads.
  * **Worker Thread** processes most of the messages related to the PBFT protocol. In the current version, we allow only one worker thread. In the codebase, the thread with identifier 0 points to the worker thread.
  * **Batch Threads** initializes transaction managers and creates a batch of requests. As we allow multiple batch threads in the system, the count for these can be specified using the configuration parameter BATCH_THREADS. As each batch thread is also a process threads, so this value has to be manually added in the parameter THREAD_CNT.
  * **Execute Thread** is used to execute the client requests, update the database, add a block to the blockchain and create a client response. We permit only one execute thread in the system.
  * **Checkpoint Thread** helps to create and send periodic checkpoints. We permit only one checkpoint thread in the system.
In ResilientDB, each thread is created in the main.cpp (or client_main.cpp), and on calling a thread's run() function, it works till the execution is not done. 
