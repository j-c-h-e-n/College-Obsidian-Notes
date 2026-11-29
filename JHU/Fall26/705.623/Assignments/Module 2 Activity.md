#### 1. **Your Real World Graph (Lecture 2A)**

Choose a familiar real-world system from work, daily life, or personal interest that can be modeled as a graph or network (e.g., team collaboration at work, commute routes or public transit, a social/professional network, etc.).

- For your chosen system, write 3–5 sentences describing your graph to answer: What are the nodes? What are the edges (connections)? Are the edges directed or undirected? Are the edges weighted (e.g., cost, distant, time, etc.)? 
- Implement the graph in Python using `networkx`, adding nodes and edges programmatically.

My system reflects a theoretical week for a commercial pilot who has a packed flying schedule, transporting customers between a few set locations within the United States. The pilot has to make 8 flights in the next week between BWI (Baltimore-Washington International), LaGuardia (New York City), Gary/Chicago (Indiana), SFO (San Francisco International Airport), and IAH (George Bush Intercontinental Airport in Houston). As these are flights, the graph will have weighted directed edges that represent the departure and arrival locations, as well as the amount of time that it takes to fly in minutes. For simplification, round-trip flights will have the same cost flying there and back.

```python
import networkx as nx

transit_graph = nx.DiGraph()

# Airports
stops = [
    "BWI (Maryland)",
    "LaGuardia NYC Airport (New York)",
    "Gary/Chicago International Airport (Indiana)",
    "San Francisco International Airport (California)",
    "George Bush Intercontinental Airport (Texas)",
]
transit_graph.add_nodes_from(stops)

# Departure, Arrival, Time in Minutes
routes = [
    ("BWI (Maryland)", "LaGuardia NYC Airport (New York)", 65),
    ("LaGuardia NYC Airport (New York)", "BWI (Maryland)", 65),
    ("BWI (Maryland)", "Gary/Chicago International Airport (Indiana)", 130),
    ("Gary/Chicago International Airport (Indiana)", "San Francisco International Airport (California)", 270),
    ("San Francisco International Airport (California)", "George Bush Intercontinental Airport (Texas)", 230),
    ("George Bush Intercontinental Airport (Texas)", "LaGuardia NYC Airport (New York)", 200),
    ("LaGuardia NYC Airport (New York)", "San Francisco International Airport (California)", 415),
    ("San Francisco International Airport (California)", "BWI (Maryland)", 365),
]
transit_graph.add_weighted_edges_from(routes)

nx.draw(transit_graph)
```
![[Pasted image 20260913194028.png|500]]
The graph was generated with `networkx` which unfortunately has very limited graphing options as they aim remove graphing visualizations to become analysis oriented in future development instead.

---

#### 2. **Choose the Right Graph Traversal for AI Problems (Lecture 2B)**

For each scenario, (1) Choose the traversal algorithm (BFS or DFS), (2) Justify your choice conceptually using algorithm properties discussed in lecture. 

- **Scenario A - Emergency Dispatch**  
    An AI system must find the nearest available emergency vehicle in a city. All roads take approximately the same time to traverse.

	- BFS would be the better solution as DFS prioritizes recursive deep search. The solution it finds may be one of the furthest emergency vehicles in the city. BFS on the other hand will cover every closest path before exploring a layer farther away.
	
- **Scenario B - Dependency Analysis**  
    An AI tool analyzes dependencies between software modules to detect cycles and understand build or execution order. The dependency graph is directed.

	- DFS is the more effective algorithm as it prioritizes recursively tunneling down which allows it to discover cycles. Its recursive and ordered nature allows easily direct dependency graph building. 

- **Scenario C - Maze Exploration**  
    An AI agent explores an unknown maze and must determine whether any path exists from the entrance to the exit. The agent does not need the shortest path.

	- DFS is the better algorithm purely because it is far more computationally efficient than BFS. DFS requires $O(b*m)$ of space on the frontier whereas BFS requires $O(b^d)$ to store the frontier, $b$ is the branching factor, $m$ is the maximum depth, and $d$ is the solution depth. DFS also comes with the benefit that once a dead-end is reached, it backtracks until an open path is available, making it explore far less paths on average compared to BFS.

---

#### 3. **MSTs and Shortest Paths (Lecture 2C & 2D)**

For each scenario, answer (1) Which type of graph problem does this represent: Minimum Spanning Tree or Shortest Path? (2) Briefly explain why this choice is appropriate.

- **Scenario A - Data Center Server Wiring**  
    A company is setting up a new data center with multiple server racks. Each possible cable connection between two racks has an associated installation cost. The goal is to ensure that all racks can communicate while keeping the total wiring cost as low as possible.

	- A Minimum Spanning Tree is most likely used here as MSTs prioritize having the lowest total edge (wiring) cost. A Shortest Path algorithm does not fulfill its requirements as they instead prioritize minimizing the cost between the start and directed connected target, not aimed at lowering the global cost.

- **Scenario B - Package Delivery Route**  
    A delivery driver must travel from a warehouse to a specific customer location. Roads between locations have different travel times, and traffic conditions affect the total cost of travel. The goal is to find the most efficient route between two locations.

	- The Shortest Path algorithm is most effective for this situation as we are only focused on optimizing the cost of travel between two points rather than a global picture.

- **Scenario C - Smart Agriculture Sensor Network**  
    A farm deploys soil and weather sensors across a large area. Each possible wireless link between sensors has an installation and maintenance cost. The goal is to ensure all sensors can transmit data while minimizing total network cost.

	- This problem is most favorable for a Minimum Spanning Tree as it prioritizes minimizing global cost in the form of optimizing infrastructure costs while balancing network data transfer bandwidths. 