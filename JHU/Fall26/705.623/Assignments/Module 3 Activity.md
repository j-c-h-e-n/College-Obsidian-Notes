#### 1. **Is this Dynamic Programming? (Lecture 3A)**

For each problem below, determine whether dynamic programming is an appropriate approach. Justify your answers by considering the two key properties:

- Optimal substructure: Can an optimal solution be constructed from optimal solutions to smaller subproblems?
- Overlapping subproblems: Are the same subproblems solved repeatedly?

If dynamic programming is not appropriate, identify a more suitable approach, such as divide-and-conquer, greedy, or straightforward recursion, and briefly explain why.

- Merge sort: Merge sort splits an array into two halves, sorts each half recursively, then merges. 

	- Dynamic programming is not an appropriate approach to merge sort as there is only optimal substructures but no overlapping subproblems. There exists an optimal solution to each subproblem, but it is not the same subproblem every time. This means that the same solution cannot be repeatedly used to solve subproblems.

- Towers of Hanoi: Move _n_ disks from peg A to peg C using peg B, obeying the size rule (each disk has a distinct size and smaller disks must always be on top of larger disks).

	- Dynamic programming is not an appropriate approach to the Towers of Hanoi. The Towers of Hanoi does fulfill the optimal substructure requirement as solving the entire problem means that there is an optimal sequence of moves to transfer discs from one peg to another. However, the same subproblem is not solved repeatedly as the outcome of every step is distinct. A better approach would be straightforward recursion.

- Minimum coin change: Given a set of coin denominations (e.g., [1, 5, 10]) and a target amount, find the minimum number of coins needed.

	- Dynamic programming is appropriate for calculating the minimal number of coins for change as this problem exhibits both optimal substructure and overlapping subproblems. The problem exhibits optimal substructure as it there exists an optimal solution to every possible subproblem as you take globally optimal steps. The problem also demonstrates that it has overlapping subproblems as every outcome for the set of coin denominations can be calculated and stored beforehand (memoization), allowing instant retrieval for repeated subproblem solving.

---

#### 2.  **Climbing Stairs (Lecture 3B)**

You are climbing a staircase with _n_ steps. You can climb either 1 step or 2 steps at a time.  
How many distinct ways are there to reach the top?

Answer the following:

- Define the DP state.
	- Let $dp(i)$ be the total number of distinct ways to reach step $i$.
- Write the recurrence relation and base cases.
	- Recurrence: $dp(i) = dp(i-1) + dp(i-2)$ for $i \geq 2$.
	- Base: $dp(0) = 0$, $dp(1) = 1$.
- Explain why this problem has:
    - Optimal substructure
	    -  There are multiple valid paths to get to step $i$ and so there are optimal paths to get to step $i$. This means, an optimal solution to step $n$ can be built from the optimal paths created from steps $1 \leq i \lt n$.
    - Overlapping subproblems.
	    - $dp(n)$ requires solving $dp(n-1)$ and $dp(n-2)$ which both recurse into separate branches containing the same calculations. Thus each $dp(i)$ can be memorized and immediately retrieved for repeat calculations. 
- Compare the two implementations below: 
    - What is shared between the two approaches? 
	    - Both share the same core logic of DP (recurrence relation) and the same time complexity of $O(n)$.
    - What is the key difference in execution order?
	    - The Top-Down approach uses recursion to evaluate, being a lazy method of calculating through the recursive stack, going from n to 0 and back up. The Bottom-Up approach iteratively computes and assigns the number of steps through a list from 0 to n.
    - Which approach uses more memory, and why?
		- The recursive method will use more memory as it creates a stack and also passes a list, whereas the bottom-up memory only allocates a list to handle all computation.
    - Which would you choose for large _n_, and why?
	    - I would use the tabulated Bottom-Up approach for a large $n$ so that the maximum stack depth limit is not reached.

```python
  # Top-Down (Memoized)
  def climb_td(n, memo):
    if n in memo:
      return memo[n]
    memo[n] = climb_td(n-1, memo) + climb_td(n-2, memo)
    return memo[n]
```

```python
  # Bottom-Up (Tabulated)
  def climb_bu(n):
    dp = [0] * (n+1)
    dp[0], dp[1] = 1, 1
    for i in range(2, n+1):
      dp[i] = dp[i-1] + dp[i-2]
    return dp[n]
```

Note: This is a counting DP problem, not an optimization problem, but it still satisfies the DP properties.

---

#### 3.  **Bellman Update in Code (Lecture 3C)**

You are given a weighted directed graph as a list of edges.

```python
 python 
  
  edges = [
    ('A', 'B', 4),
    ('A', 'C', 2),
    ('C', 'B', -1),
    ('B', 'D', 2),
    ('C', 'D', 5)
  ] 
```

Answer the following:

- Write the Bellman equation for the value (distance) of node B.
	- $d(B) = min(d(B), d(A) + 4, d(C) -1)$
- Describe in plain language what this equation is computing
	- This equation (based on the `bellman_update` below) updates the current distance to Node B with the new shortest distance by checking if creating a path through its neighbors would yield a lower total cost.
- Complete the function below to perform one Bellman relaxation pass over all edges:
    - Initialize `dist` appropriately (assume source is A unless stated otherwise). 
    - Run one update pass and report the updated distances.
	    - `{'A': 0, 'B': 1, 'C': 2, 'D': 3}`

```python
 
def bellman_update(dist, edges):
    for u, v, w in edges:
        if dist[u] + w < dist[v]:
            dist[v] = dist[u] + w
    return dist
    
    
# Initialization 
nodes = ['A', 'B', 'C', 'D'] 
dist = {'A': float('inf'), 'B': float('inf'), 'C': float('inf')}
dist['A'] = 0 
edges = [ 
	('A', 'B', 4), 
	('A', 'C', 2), 
	('C', 'B', -1), 
	('B', 'D', 2), 
	('C', 'D', 5) 
] 

dist = bellman_update(dist, edges)
```