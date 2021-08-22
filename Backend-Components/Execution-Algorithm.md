## Introduction

**Evaluator** provides a list of algorithms for [**CollectiveQueryPlan**](Collective-Query-Plan) to evaluate groupers. 
A grouper is a node resolving the computation of a set of nodes in the collective query plan.
It is the mechanism in our framework to utilize shared computation and execute them efficiently and jointly.
While [**CollectiveQueryPlan**](Collective-Query-Plan) focuses on handling the massive graph structure and the complicated dependencies between spreadsheet formulae to form groupers,
**Evaluator** focuses on abstracted problems of how to evaluate a set of primitives of the same type most efficiently without worrying about their dependencies and relationships.

## Description

**Evaluator** consists of a set of **Algorithm**s(``cpp/include/evaluation/algorithm/algorithm.h``).
Each **Algorithm** defines the format of its input data, the implmentation of the evaluation algorithm, and the cost model.

**Algorithm**s can be futher divided into two categories: **AggregateAlgorithm** (``cpp/include/evaluation/algorithm/aggregate_algorithm.h``) and **FilterAlgorithm** (``cpp/include/evaluation/algorithm/filter_algorithm.h``).
* **AggregateAlgorithm** is the base class for all the execution algorithms of ``primitives::GroupAggregate``.
It has an input adaptor, **GroupAggregateAdaptor**, which responsible for interacting with [**CollectiveQueryPlan**](Collective-Query-Plan) and collect input data in the required format of **AggregateAlgorithm**.

    Each **AggregateAlgorithm** takes an aggregation function, a sequence of data, as well as a set of range queries and returns the aggregation results of those range queries on the data sequence.


* **FilterAlgorithm** is the base class for all the execution algorithms of ``primitives::GroupFilter``.
It has an input adaptor, **GroupFilterAdaptor**, which responsible for interacting with [**CollectiveQueryPlan**](Collective-Query-Plan) and collect input data in the required format of **FilterAlgorithm**.

    Each **FilterAlgorithm** takes a set of data in a rectangular region, a set of criteria spercifying the original single filters and returns a data sequence for each filter.

### File List

```
cpp/include/evaluation/algorithm/aggregate_algorithm.h
cpp/include/evaluation/algorithm/algorithm.h
cpp/include/evaluation/algorithm/brute_force_aggregate.h
cpp/include/evaluation/algorithm/brute_force_filter.h
cpp/include/evaluation/algorithm/filter_algorithm.h
cpp/include/evaluation/algorithm/running_total_aggregate.h
cpp/include/evaluation/algorithm/sorted_by_hash_filter.h
cpp/include/evaluation/algorithm/sorted_filter.h
cpp/include/evaluation/algorithm/union_find_aggregate.h
```

### Dependencies

**Evaluator** interacts with only [**CollectiveQueryPlan**](Collective-Query-Plan).
**Algorithm**s in **Evaluator** are called by ``graph::Primitive::Evaluate()`` method in [**CollectiveQueryPlan**](Collective-Query-Plan).
To evaluate a grouper, ``graph::Primitive::Evaluate()`` is responsible for preparing input data and select a proper **Algorithm**.
And **Algorithm** do the job of computation.

## Limitation and Improvement

Detailed descriptions for each limitation and possible improvement. Use example to illustrate when possible.

## Related Pull Requests

List all the pull requests related to the current component.