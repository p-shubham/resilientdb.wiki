#### Client Queries (Requests)

In ResilientDB, after successful key exchange, clients create and send their requests. To reduce the cost of consensus, we require clients to batch their queries in a single request of type ClientQueryBatch. We allow clients to send two different types of queries:
* Clients can generate a YCSB query of type YCSBClientQueryMessage. We provide several configuration parameters that can be used to modify the characteristics of the YCSB query.
* Clients can generate inputs for a Banking application. Our ResilientDB is already loaded with Smart Contracts for a Banking, which allow a client to transfer, deposit or withdraw some amount. The details of these smart contracts can be found in smart_contracts/smart_contract.h.
At each client, there is a Client Thread that creates a request of type ClientQueryBatch and adds a batch of queries (BATCH_SIZE) to that request. Next, this request is sent to the primary replica. This functionality can be found in the file system/client_thread.cpp. 
![Threads](https://gupta-suyash.github.io/blogs/pipeline.png)
