##### Thread Interface
The thread interface abstracts the job of a handler thread by providing the assumption that such an object would require a Setup(), Start(), and Teardown() phase to represent the lifetime behavior.
this makes it easier to launch threads from a high-overview + incorporate error handling through the use of teardown given an unexpected logical edgecase

each of the following objects are instances of the thread interface..

##### Etl_http_server
###### GREEN 

Interfaces between the etl framework and the end-user. Using HTTP JSON requests, the user is able to query usage, debug, or provisioning data regarding the state of the running system.

##### Etl_database
###### PURPLE

Manages session states, and global data between the running system. Data involves the query time of present and past etl clusters, in addition to errors encountered during runtime.

##### Etl_provisioner
###### RED

Responsible for provisioning, destroying, and managing running etl clusters to optimize system usage. The supervisor may also perform error handling and reporting on clusters that exit in an unsafe or uncomplete state.

##### Etl_messenger
###### BLUE

Responsible for reporting critical events encountered during runtime through the use of logging, emails, or other mediums.


##### Etl_cache
###### YELLOW
```
                           (database.request)        (messenger.request)
		                 c1/c2                      c3/c4
etl_http_server  —----------- etl_database —----------- etl_messenger
            |                                        |  
            |                                        |  c7/c8  (provisioner.request)
            |                                        | 
	    L—------------------------------- etl_provisioner
                          c5/c6		             |
	          (provisioner.request)              |	c9/c10 (cache.request)
				                     |	
			                         etl_cache
```
* interrupt channel 
connected to all threads, allows any thread to initiate a shutdown or core event

## channels
(c1) etl_http_server —------> etl_database 
(c2) etl_http_server ←—----- etl_database

(c3) etl_database —------> etl_messenger
(c4) etl_database ←—----- etl_messenger

(c5) etl_http_server —------> etl_provisioner
(c6) etl_http_server ←—----- etl_provisioner

(c7) etl_provisioner —------> etl_database
(c8) etl_provisioner ←—----- etl_database




















Startup process…

1. Initiate the startup() of each thread


Startup Sequence
a. Messenger (needed in-case the proceeding threads need logging or email capabilities during startup)
b. Database (needed in-case the supervisor or http threads need to populate data on startup)
b. Supervisor (we need a way to provision clusters if we are receiving requests before we can)
c. HTTP_Server (the gateway to the etl cluster should be the last startup)


2. Run the start() sequence
3. If we encounter a system interrupt, call the teardown() function

Teardown Sequence
a. HTTP_Server (close the gateway, stop new requests from flooding into the servers)
b. Supervisor (THIS WILL TAKE THE LONGEST - clean channels and finish processing)
c. Database (the supervisor might need to store data while finishing, close after)
d. Messenger (the preceding threads might need to log, or send alerts of failure during shutdown)



Detailed Overview of the Teardown Sequence

1. HTTP_Server
empty the c2 response queue
terminate the c2 queue handler goroutine
empty the c6 response queue
terminate the c6 queue handler goroutine
terminate the HTTP JSON goroutine



2. Supervisor
3. Database
empty the c1 request queue
terminate the c1 queue handler goroutine
empty the c7 request queue
terminate the c7 queue handler goroutine
empty the c3 request queue
terminate the c3 queue handler goroutine
empty the c4 response queue
terminate the c4 queue handler goroutine
