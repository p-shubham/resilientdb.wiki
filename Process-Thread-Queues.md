#### Process Threads Queues

ResilientDB also includes several queues for process threads. The total count for these queues and their functionalities are present in system/work_queue.cpp. These queues are used by the input threads to forward incoming messages to the process threads and employed by the process threads to communicate among each other. To implement these queues, we use the lock-free data-structures available in Boost libraries.
* We have a dedicated queue for the Worker thread. In the code, this queue is represented as work_queue[0]. 
* Although we permit multiple Batch threads, we require these to access a common queue. In the code, this queue is represented as new_txn_queue.
* We associate a large number of queues with the Execute thread. In specific, the Execute thread accesses a total of index size queues where index size = 2 * CLIENT_NODE_CNT * MAX_TXN_IN_FLIGHT. In the code, depending on the batch identifier, Execute thread selects a specific work_queue.
* We have a dedicated queue for the Checkpoint thread. In the code, this queue is represented as work_queue[indexside + 1].
The starting point for all the process threads is the run() function in system/worker_thread.cpp. In this function, these threads continuously check their queues for an incoming message. Once they dequeue a valid message, they start processing that message.
