## Introduction

### What is the cluster.tools Core?
The core is a central monolith process responsible for orchestrating the execution of various cloud processes. It performs orchestration through various asynchronous modules that are each responsible for a subset of functionality needed by cloud functions to achieve high availability orchestration.

### What is the Core Responsible For?
The functionality of the core can be broken down into:
1. Relaying Requests for Dynamic  Execution of Cloud Functions.
2. Load Balancing Dynamic Execution Requests.
3. Central Configuration Management
4. Central Logging
5. Central Caching
6. Central Statistic Management
7. Availability through Mounting/Unmounting

### What is the Core NOT Responsible For?
1. Execution of Cloud Functions

## Relaying Requests for Dynamic Execution 

The core offers the ability to act as a Facade for calling one to many independently developed cloud functions. What this means is the core is not responsible for the execution of any code itself, but rather the calling of these functions over HTTP REST. The design choice behind this was to decouple the code responsible for acting as the Facade wrapper and the code responsible for performing execution. Through decoupling we can guarantee that two independently developed functions are isolated from each other as they are unable to hook/link to each other through a singular binary. Through decoupling we also guarantee that a crash of an independently isolated function has no impact on the availability of the core or unrelated functions.

## Load Balancing Dynamic Execution Requests 

High availability through load balancing can only be achieved when the same cloud module is available on more than one registered processor. As the core receives dynamic execution requests for a cloud module:function it will look to see what processors support the requested module and whether the function exists within the module. When more than one processor is found advertising support for the desired module:cluster we will distribute execution calls to each processor in a round robin fashion.

## Central Configuration Management