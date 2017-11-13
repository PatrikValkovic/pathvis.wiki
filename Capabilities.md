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

Visualziation will take place in two primary spaces. First is grid space, where will be proccess of algorithm visualized by color of the column. Second space is ordinary graph view (world-space), where proccess will be visualized by different color of edges and nodes. Possible realization is below. Each space have it's own renderer, that will responsible for correct rendering of the space.

![Island visualziation](island_graph.png)

Each algortihm can set own group of properties, that will be show on nodes, respectively edges. How will be properties shown depends on used renderer. For grid-space renderer, properties will be shown in the cell. For world-space renderer, properties will be shown after hover over desired element.

Each algorithm will have also text output, that describes whats happening in the algorithm and will inform user about workflow of algorithm.

If you are planning to build your own renderer, or you want to know, how it is work under the hood, there will be wiki section for that soon.

## Space building

> Following section describes proccess, when users create their own spaces. Because our primary goal is to visualize proccess of algorithms, following capabilities doesn't have to get into the resulting library.

Our target is to provide users knowledge of how different algorithms works in different situations. Because we cannot cover all possible situations, we provide user functionality of creating their own configurations of spaces.

Library self can generate following configurations in grid-space:
- Empty configuration, where will be no obtacles.
- Random obtacles configuration, where will be few solid obtacles.
- Maze configuration, where will library generate maze with more possible ways.
- Random throughput configuration, where each cell will have random weight.
- Transition throughput configuration, where will be random cells with height weight (primary cells) and weights will be smaller based on distance from the primary cell.

Library self can generate following configurations in world-space:
- Random positive configuration, where nodes will be places randomly and weights od edges will be positive.
- Random negative configuration, where nodes will be places randomly and weights of edges can have negative value.

Library self will have prepared configurations, that will represent interesting situations (typically best-cases and worst-cases) for algorithms.

Each configuration can be edit by user and algorithms than must work also on that configuration.

## Import/Export

Library will allows users to colaborate and provide funcionality for exporting and importing of the configurations. Library will have it's own format of storing data.

Because this funcionallity is the least important, more information will be write after work on it will start.