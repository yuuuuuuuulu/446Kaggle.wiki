
## Overview

Dataspread-workbench system can be divided into 3 parts: [front-end][dataspreadfrontend], [middle-end][dataspreadbackend], and [back-end][dataspreadbackend].

The front-end is written in JavaScript, mainly responsible for interacting with users and converting user operations into requests.

The middle-end is written in Go, mainly responsible for handling HTTP requests and interacting with the back-end to resolve them.

The back-end is written in C++, mainly responsible for performing intensive computation.

## Components

![Architecture](./Images/SystemArch.png)

Dataspread-workbench system can be further divided into the following components, with a relationship shown in the figure above:
* **FrontEnd**: interact with users and convertuser operations into requests
* [**Scheduler**](Formula-Scheduler): Whenever there is an update on cells, [**Scheduler**](Formula-Scheduler) will automatically collect a set of formulae to be reevaluated and schedule the computation. 
[**Parser**](Parser-and-Decomposer) is called to construct an initial plan. 
Then [**CollectiveQueryPlan**](Collective-Query-Plan) is called to evaluate those formulae. 
Finally, The results after evaluation will be collected from [**DataManager**](Data-Manager).
* [**Parser**](Parser-and-Decomposer): 
* [**CollectiveQueryPlan**](Collective-Query-Plan): 
* [**Optimizer**](Formula-Optimizer): 
* [**Evaluator**](Execution-Algorithm): 
* [**DataManager**](Data-Manager): 

## Example



[dataspreadfrontend]: https://github.com/DataSpread-Workbench/DataspreadFrontend
[dataspreadbackend]: https://github.com/DataSpread-Workbench/DataspreadBackend


