The max flow problem is a flow in networks problem. In the max flow problem, the goal is to find the maximum flow from a vertex S for source to a vertex S for sink. The graph is a weighted, directed graph. Three main algorithms for doing this. They Are
* Ford Fulkerson
* Edmond Karp
* Dinics Algorithm
Max flow does also solve another problem, min cut. By finding the maximum flow in a network, we do simultaneously find the min cut of the graph, i.e. the set of edges with a minimum weight that have to be removed from G, so there is no path from S(start) to S(sink) in the graph G.

Min cut theorem:
```
The maximum flow has a value equal to the minimum cut
```
