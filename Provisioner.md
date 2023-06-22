##### How is provisioning handled?

Each channel (et and tl) has an associated threshold and growth factor. The developer has the option of specifying these quanities to
best match the ETL-process they are implementing or used the default as defined by the ETLFramework.

- Data Unit: A single object or structure past to the channel that is required by the next E-T-L function.
- Threshold (int): When 
- Growth Factor (double): By what scale should the number of successive functions exist if a channel is considered "congested"

The theoretical concept of provisioning, monitoring, and running functions that adhere to the extract-transform-load (ETL) model has been abstracted into 3 components which hold an independent responsibility.

! Please read the documentation for etl clusters before proceeding. The concepts of provisioning goroutines, monitored channels, and crash recovery is not explained in this documentation; it is required to understand the supervisor-monitor-cluster abstraction.

supervisor
The supervisor is responsible for listening over the c5 channel for asynchronous requests to provision new e-t-l data processing.


data
~ identifier -> cluster interface
~ identifier -> cluster config


! a supervisor observes 0 to many monitors

monitor
The monitor is responsible for monitoring the state of the channels that connect the extract-transform-load function routines. If a channel is congested, the monitor is responsible for provisioning a new successive function in accordance with the growth-factor policy and increasing the channel threshold.


data
~ cluster interface
~ pointer to a cluster config (owned by the supervisor; borrowed by the monitor)
~ the etChannel and tlChannel needed to monitor throughput
~ statistics data


! a monitor tracks the performance of a cluster

cluster
The cluster is an interface-based abstraction that contains the functions: (1) extract, (2) transform, and (3) load; the business-logic components required for data processing.

! a cluster is an abstraction of the functions defining the business-logic



supervisor


monitor 0


monitor 1


monitor 2
