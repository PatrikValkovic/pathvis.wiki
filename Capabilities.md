Library is still in development, so following section is just a draft of capabilities, that should library have in the end of the development.

## Algorithms 

Library will be able to visualize basic path-finding algortihms. Library targets only node-to-all algortihms, that means path between two points (or possibly paths between point and all other points). Algorithms for finding shortest path between all nodes are currently out of scope this library.

Non-heruistic algortihms:
- Random search
- breath-first search (BFS)
- depth-first search (DFS)
- Dijkstra's algorithm

Heruistic algortihms:
- Creedy serach 
- A-start (A*)

Another algorithms, that's can be implemented later, but are currently our of scope of this library:
- Bellman-Forg algortihm (edges with negative values)
- Floyd-Warshall algorithm (all-to-all path searching algorithm)
- Any-angle path planning

## Visualization

The proccesses of algorithms are visualized using Bloc graphic library. 

Visualziation will take place in two primary spaces. First is grid space, where will be proccess of algorithm visualized by color of the column. Second space is ordinary graph view, where proccess will be visualized by different color of edges and nodes. Possible realization is below.

![Island visualziation](../island_graph.png)

Each algortihm can set own group of properties, that will be show on nodes, respectively edges.