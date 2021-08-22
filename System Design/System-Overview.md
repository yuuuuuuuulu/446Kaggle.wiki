
## Overview

Dataspread-workbench system can be divided into 3 parts: [front-end][dataspreadfrontend], [middle-end][dataspreadbackend], and [back-end][dataspreadbackend].

The front-end is written in JavaScript, mainly responsible for interacting with users and converting user operations into requests.

The middle-end is written in Go, mainly responsible for handling HTTP requests and interacting with the back-end to resolve them.

The back-end is written in C++, mainly responsible for performing intensive computation.

## Components

![Architecture](./Images/SystemArch.png)

Dataspread-workbench system can be further divided into the following components, with a relationship shown in the figure above:
* **FrontEnd**: 
* [**Scheduler**](Formula-Scheduler): 
* [**Parser**](Parser-and-Decomposer): 
* [**CollectiveQueryPlan**](Collective-Query-Plan): 
* [**Optimizer**](Formula-Optimizer): 
* [**Evaluator**](Execution-Algorithm): 
* [**DataManager**](Data-Manager): 

## Example



[dataspreadfrontend]: https://github.com/DataSpread-Workbench/DataspreadFrontend
[dataspreadbackend]: https://github.com/DataSpread-Workbench/DataspreadBackend


