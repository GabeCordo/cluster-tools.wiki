# Welcome to the cluster.tools wiki!

## Knowledge Tree

1. [Your First 15 Minutes](https://github.com/GabeCordo/cluster.tools/wiki/Your-First-15-Minutes)
2. [Core](https://github.com/GabeCordo/cluster.tools/wiki/Core)
   1. Intro to Clusters
   2. Intro to Modules
   3. Intro to Mounting
   4. Intro to Processors
   5. Config Management
   6. Statistics
   7. Scheduling
   8. Caching
   9. Load Balancing
   
3. [Processors](https://github.com/GabeCordo/cluster.tools/wiki/Processors) 
   1. Extract, Transform, Load
   2. Lambda (future)
   3. Batch vs Stream


## Roadmap

1. Improved Test Coverage
2. Authentication / Security
3. Zoned Permissions

## Other

### Features (outdated)

1. Config for persistent and configurable data
2. Auth endpoints can be dynamically added to the system upon startup through the config
3. Dynamic provisioning of cluster functions
4. Statistics and Usage data storage for clusters called during the session
5. Clean Teardown
   - even if the system has a SIGINT called or has been requested to shutdown, the system will not complete until every started ETL process completes
6. Deadlock avoidance with ETL clusters
   - as it stands, if a cluster is in deadlock and the system must wait for it to complete before terminating, the system will never shutdown
7. Guarantee that all queues are cleaned up + processed before completion
8. Dynamic provisioning of Clusters over RPC
9. Static Mounting of Clusters
   - before a Cluster can be used, it must be marked as "mounted" in the config files. This is to avoid newly added functions (that may be under review) being automatically deployed into production.
11. Mounting and Demounting Clusters for Use During Runtime
   - in the case that a Cluster is triggering errors or runtime issues, it may be dismounted such that it cannot be invoked further.
