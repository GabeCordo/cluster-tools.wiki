## 2 Minute Intro
Processors are as straightforward as they sound, they are responsible for performing the compute requested by the cluster.tools process. Best of all, processors are entirely decentralized from the cluster.tools platform meaning anyone can develop their own runtime hooks for the cluster.tools framework. This provides the community with the ability to expand the language runtimes offered without having to rebuild any of the config management, scheduling, statistic capture, load balancing, or rpc tools included in the cluster.tools core.

## Background
The cluster.tools framework is made up of multiple modules to delivery functionality discussed briefly in the intro. Such functionality is referenced here on out as the core, while functionality related to scaling and code execution is referred to as the processor. In previous (premature) designs the core and processor made up a singular process responsible for all functionality. This design introduced several problems as a result of coupling the core and processor:

1. a crash of the processor resulted in a crash of the core. (MTBF issue)
2. build changes to the processor required build changes to the core. (Single Responsibility Failure)
3. meeting increased demand of processors had to be done through vertical scaling (Scaling Failure)
4. a processor containing code from two organizations would be attached to a singular core (Isolation/Security Problem)

There are more that can be used to justify the time spent on modifying the original design but this is enough to highlight the problem that was at hand.

## The Solution
The chosen solution was to decouple the core and processor into independent binaries. Even further choosing to create a standard interface for processors and cores to communicate that there could be multiple implementations of the processor runtime such that the core never had to change. The HTTP protocol was chosen as the communication interface with JSON being the representation used to pass objects between the two processes. Hence, creating a language independent interface allowing a processor runtime to be built in any language.

### Core-Processor Messages

1. Processor Connect
2. Processor Register Module
3. Core Provision on Processor
4. Processor Disconnect

## Inspiration
The inspiration behind decentralizing the processing engine and the core framework was to give third party developers the ability to create their own runtimes to avoid platform-lock while also giving developers the ability to customize how scaling is performed without having to modify config management, load balancing, scheduling, or remote calls from a  singular point. Processors is one of the main selling point of the cluster.tools platform as it allows developers to focus on the important tools while leveraging 