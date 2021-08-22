
## Overview

Dataspread-workbench system can be divided into 3 parts: [front-end][dataspreadfrontend], [middle-end][dataspreadbackend], and [back-end][dataspreadbackend].

The front-end is written in JavaScript, mainly responsible for interacting with users and converting user operations into requests.

The middle-end is written in Go, mainly responsible for handling HTTP requests and interacting with the back-end to resolve them.

The back-end is written in C++, mainly responsible for performing intensive computation.

## Components

![Architecture](./Images/SystemArch.png)

Dataspread-workbench system can be further divided into the following components, with a relationship shown in the figure above:
* **FrontEnd**: Interact with users and convert user operations into requests(To be improved by Zhenyu)
* [**Scheduler**](Formula-Scheduler): Whenever there is an update on cells, [**Scheduler**](Formula-Scheduler) will automatically collect a set of formulae to be reevaluated and schedule the computation. 
[**Parser**](Parser-and-Decomposer) is called to construct an initial plan. 
Then [**CollectiveQueryPlan**](Collective-Query-Plan) is called to evaluate those formulae. 
Finally, The results after evaluation will be collected from [**DataManager**](Data-Manager).
* [**Parser**](Parser-and-Decomposer): Transform a set of formulae presented as strings into an abstract syntax tree. Then further decompose the tree into a graph of _primitives_(building blocks to white box spreadsheet formulae) which we called a _collective query plan_.
* [**CollectiveQueryPlan**](Collective-Query-Plan): A graph structure consists of primitives. Each primitive is computed by its corresponding [**Evaluator**](Execution-Algorithm). After a [**CollectiveQueryPlan**](Collective-Query-Plan) is evaluated, the results will be updated through [**DataManager**](Data-Manager).
* [**Optimizer**](Formula-Optimizer): Manipulate and transform a [**CollectiveQueryPlan**](Collective-Query-Plan) to the one with best efficiency based on the cost model defined in [**CollectiveQueryPlan**](Collective-Query-Plan).
* [**Evaluator**](Execution-Algorithm): Contains a list of algorithms to evaluate primitives jointly.
* [**DataManager**](Data-Manager): Keep and manage data in both memory and disks. 
It provides necessary data to [**CollectiveQueryPlan**](Collective-Query-Plan) during formulae evaluation.
Then send the updated cells/results to [**Scheduler**](Formula-Scheduler).

## Example

Here we illustrate how each component works via a simple example of evaluating ``B1 = SUM(A1:A100)``.

1. **FrontEnd**: Users interact with the front-end and type ``= SUM(A1:A100)`` in ``B1``. Then a request to update cell ``B1`` will be sent to [**Scheduler**](Formula-Scheduler).
2. [**Scheduler**](Formula-Scheduler): Collect all the formulae depend on ``B1`` and send them to [**Parser**](Parser-and-Decomposer). In this example, there is only one formula which is ``B1 = SUM(A1:A100)``.
3. [**Parser**](Parser-and-Decomposer): First decompose ``B1 = SUM(A1:A100)`` into an AST consists of nodes ``B1``, ``SUM`` and ``A1:A100``. 
Then decompose ``SUM`` into primitives ``Aggregate(+)``.
Finally, return the resulted collective query plan to [**Scheduler**](Formula-Scheduler).
4. [**Scheduler**](Formula-Scheduler): Collect all the formulae depend on ``B1`` and send them to [**Parser**](Parser-and-Decomposer). In this example, there is only one formula which is ``B1 = SUM(A1:A100)``.

* [**CollectiveQueryPlan**](Collective-Query-Plan): A graph structure consists of primitives. Each primitive is computed by its corresponding [**Evaluator**](Execution-Algorithm). After a [**CollectiveQueryPlan**](Collective-Query-Plan) is evaluated, the results will be updated through [**DataManager**](Data-Manager).
* [**Optimizer**](Formula-Optimizer): Manipulate and transform a [**CollectiveQueryPlan**](Collective-Query-Plan) to the one with best efficiency based on the cost model defined in [**CollectiveQueryPlan**](Collective-Query-Plan).
* [**Evaluator**](Execution-Algorithm): Contains a list of algorithms to evaluate primitives jointly.
* [**DataManager**](Data-Manager): Keep and manage data in both memory and disks. 
It provides necessary data to [**CollectiveQueryPlan**](Collective-Query-Plan) during formulae evaluation.
Then send the updated cells/results to [**Scheduler**](Formula-Scheduler).



[dataspreadfrontend]: https://github.com/DataSpread-Workbench/DataspreadFrontend
[dataspreadbackend]: https://github.com/DataSpread-Workbench/DataspreadBackend


