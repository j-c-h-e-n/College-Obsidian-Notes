#### **1. When Optimal Is Not an Option (Lecture 3D/4A)**

Choose one scenario: 

- GPS navigation with live traffic
- Chess AI with a 1-second move limit
- Warehouse robot avoiding moving obstacles
- Automated stock-trading system

Answer the following briefly:

**Automated Stock-Trading System**

(a) **Objective:** What is this system trying to optimize?
- The system is trying to maximize the amount of money earned through stock gains over a set period of time by optimizing stock entries and exits.

(b) **Breakdown:** Why is computing the globally optimal solution impractical here?
- There are too many unknown variables. You are not only trying to optimize returns, but you're also trying to optimize them when you have competition such as hedge funds, day traders, and other AI algorithms. Spending compute and time trying to optimize entries and exits can be extremely costly especially when other groups with more resources have access to real-time stock influencing information.

(c) **Constraint:** Which matters most - Time, memory, environment changes, uncertainty?
- Uncertainty and time matters the most in terms of constraints. This is because there is simply too much information, misinformation, and a general lack of reliable factors that can provide a deterministic prediction into the trend of a stock. There must be a "this is good enough" approach as trying to predict the future is a near impossible task as the stock market is a chaotic environment. Time is a huge factor as spending too much time making analysis and generating a high confidence rating can result in massive lost profits on potential growth as competitors with far more established information and connections than the individual creator has already entered or exited their positions before the rest of the market can follow.

(d) **Decision Shift:** If the system must act now, what guarantee must be given up, and what is gained instead?
- There are no guarantees in the stock market, there is only "what is likely" and "what is unlikely" and these factors can even be heavily skewed by extraneous factors such as spontaneous market exits, misleading news, and the overall instability of the stock market. The only "guarantee" is that the market will always grow over time. If the system must act now, the system gives up confidence, but gains the anticipation of potential returns or potential losses.

---

#### **2. The Cost of Greedy Decisions (Lecture 4B)**

Choose one algorithm from Lecture 4B:

- Greedy Best-First Search
- Hill Climbing
- Beam Search

Answer the following:

Chosen Algorithm: Hill Climbing

(a) **Dominant Operation:** What operation dominates the runtime of this algorithm?
- Finding the neighbor (`next <- neighbor with highest h`) with the highest $h(n)$ dominates the runtime of Hill Climbing. 

(b) **Key Complexity Drivers:** Identify two factors that most affect runtime: Branching factor, depth/number of iterations, beam width, heuristic evaluation cost.
- The branching and depth impact the runtime the most. The branching factor as it continuously looks for the neighbor with the highest h at every iterative step, and the depth as it represents the total amount of iterations required to reach the algorithm's solution.

(c) **Why It Scales:** Explain why this algorithm typically runs faster than exhaustive or exact search.
-  Hill Climbing is an approximation algorithm that searches its pre-defined vicinity for other points of the curve (neighbors) that are higher. This means, it only searches a subset of the global search space. This results in its worst-case-runtime as only $O(d*b)$. An exhaustive search would always eventually search all of its neighbors in the entire search space. This results in a runtime of $O(b^d)$ since it examines every single combination in the search space. Additionally, Hill Climbing does not keep a historical record, it simply looks for the next highest neighbor meanwhile exhaustive search would keep a track record of every visited neighbor and combination.

(d) **What It Sacrifices:** What guarantee is lost because of this greedy design?
- Hill Climbing, an approximative algorithm, gains great runtime and space improvements over the exhaustive approach, but it loses a guaranteed optimal solution.
---

#### **3. Tracing and Stress-Testing A* (Lecture 4C)**

You are given the following undirected graph. S is the Start node. G is the Goal node.

Edge costs are shown on edges. 

Heuristic values h(n) are given in the table. 

![[Pasted image 20260924214706.png]]

| **Node** | **h(n)** |
| -------- | -------- |
| S        | 6        |
| A        | 4        |
| B        | 5        |
| C        | 2        |
| D        | 3        |
| G        | 0        |

Assume:

- A* uses f(n)=g(n)+h(n).
- Ties are broken arbitrarily.
- Graph search with a closed set.

Perform these tasks:

(a) Fill in the table for the first four node expansions.

| **Expanded Node** | **g(n)** | **h(n)** | **f(n)** |
| ----------------- | -------- | -------- | -------- |
| S                 | 0        | 6        | 6        |
| A                 | 2        | 4        | 6        |
| C                 | 5        | 2        | 7        |
| G                 | 7        | 0        | 7        |

(b) Which node is expanded earlier by A* that would not necessarily be expanded early by Greedy Best-First Search? Why?
- None of the nodes would have been expanded later with Greedy Best-First Search. Greedy Best-First Search solely relies on $h(n)$ to choose the next node to expand. But if we trace the graph with GBFS we'll see the exact same expansion order as A*. We expand $S$ first as it is the starting node. Next we have to expand $A$ as that is the only node from $S$. Then, we have a choice between $C$ and $B$ but we still expand $C$ as $(h_C(n) = 2) < (h_B(n) = 5)$. Next, we still expand to the goal node $G$ as $h_G(n) = 0$, the lowest $h(n)$ in the entire graph.

(c) Now suppose the heuristic for node D is changed from h(D)=3 to h(D)=7.

- Is the heuristic still admissible? Why or why not?
- How would this change likely affect: Node expansions? Runtime?

- No the heuristic isn't admissible anymore as $h(D) = 7 > 3$, the actual optimal cost to the goal node from $D \rightarrow C \rightarrow G$. But this would not impact any node expansions or runtimes as $D$ was never a node included in the path in this particular graph.

(d) In one or two sentences, why can A* still approach exponential behavior in large graphs, even with an admissible heuristic?
- A loose heuristic can result in exponential runtime, especially when h(n) goes towards 0 as the algorithm essentially becomes Dijkstra's algorithm which expands every node possible and has a runtime of $O(b^d)$. This means that none of the potential branches are pruned, all are explored in hopes that there is a more optimized path. 