#### Input/Output Threads

In ResilientDB, for each thread, we have defined a class that represents its functionality. For input and output threads, their respective classes (InputThread and OutputThread) are defined in system/io_thread.h. In these classes, we have also defined specific functions that are run at the client or server sides. 

At the server side, each input thread receives messages from the transport layer. We have implemented transport layer functionalities in file transport/transport.cpp. In specific, we employ Nanomsg sockets to achieve socket-based communication among replicas and clients. The input/output threads use these transport layer functions to receive/send messages from/to other replicas or clients.

When an input thread receives a message, it simply places it into the work queue (work_queue). In case the message is from the client (type ClientQueryBatch), Input thread also assigns it a monotonically increasing identifier before placing it in the queue. The output thread works in the reverse direction. It dequeues a message from message queue (msg_queue) and then places it on the network. 