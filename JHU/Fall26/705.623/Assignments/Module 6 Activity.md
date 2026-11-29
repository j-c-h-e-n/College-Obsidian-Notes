#### **1. Manual Constraint Solving (Anytime)**

Let's solve a small constraint satisfication problem by hand to experience how structured reasoning works.

You are organizing a conference with four parallel workshops: Ethics in AI, NLP, Planning, Robotics

There are four guest speakers: Dr. Lin, Prof. Silva, Dr. Morales, Dr. Kwon

Each workshop must have exactly one speaker, and each speaker can only be assigned to one workshop.

Constraints: 

- Dr. Lin cannot speak in Planning.
- Dr. Lin previously attended NLP.
- Dr. Morales must speak in either NLP or Ethics.
- Dr. Kwon previously attended Ethics.
- Prof. Silva prefers Robotics but may speak in Planning if needed.

(a) Submit a valid assignment of speakers to workshops. 
- Dr. Lin -> Ethics
- Dr. Morales -> NLP
- Dr. Kwon -> Planning
- Prof Silva -> Robotics
(b) Briefly explain how you reasoned through the constraints. What strategies did you use? Did you eliminate values first? Did you backtrack? 
- I first listed out all the possible workshops each guest speaker could attend. After all were listed, I then iterated with the process of elimination, first giving Prof. Silva Robotics first.

---

#### **2.** **Reformulating the N-Queens Problem as Algebraic Constraints (Lecture 6A)**

In the lecture, we defined a Constraint Satisfaction Problem (CSP) using variables, domains, and constraints.

In this paper, [“Q’tron Neural Networks for Constraint Satisfaction” (Yue & Chen)Links to an external site.](https://ieeexplore-ieee-org.proxy1.library.jhu.edu/stamp/stamp.jsp?tp=&arnumber=1410036), you will notice that before introducing any algorithmic machinery, the authors first rewrite the CSP in mathematical form. They express constraints as equations and combine violations into a single function that measures how far a solution is from satisfying all constraints.

You do not need to understand the neural network details in the paper for this activity. Instead, focus on the modeling idea specified in Section 4: 

**A CSP can be reformulated as a system of equations, where satisfying all constraints corresponds to minimizing a global violation function.**

You will practice this reformulation step below using a reduced version of the N-Queens problem with 3 queens.

**Problem Definition:** Place 3 queens on a 3×3 board such that:

- Exactly one queen per row
- Exactly one queen per column
- At most one queen per diagonal

Let $Q_{i,j} \in {0,1}$, where $Q_{i,j}=1$ indicates a queen at row $i$, column $j$, and $Q_{i,j}=0$ otherwise.

(a) Clearly define the variables, domains, and constraints.
- Variables: $Q_{i,j}$ for $i \in \{1, 2, 3\}$ and $j \in \{1, 2, 3\}$, i for rows, j for columns, i, j being the cell at row i, column j.
- Domains: $Q_{i,j} \in \{0, 1\}$ where 1 means a Queen occupies cell i, j. 0 when a Queen doesn't occupy cell i, j.
- Constraints:
	- Exactly one queen per row.
	- Exactly one queen per column.
	- At most one queen per major and minor diagonal of length $\geq 2$.
(b) Write the row constraints as equations.
$$\sum_{j=1}^{3} Q_{1,j} = Q_{1,1} + Q_{1,2} + Q_{1,3} = 1$$
$$\sum_{j=1}^{3} Q_{2,j} = Q_{2,1} + Q_{2,2} + Q_{2,3} = 1$$
$$\sum_{j=1}^{3} Q_{3,j} = Q_{3,1} + Q_{3,2} + Q_{3,3} = 1$$
(c) Write the column constraints as equations.
$$\sum_{i=1}^{3} Q_{i,1} = Q_{1,1} + Q_{2,1} + Q_{3,1} = 1$$
$$\sum_{i=1}^{3} Q_{i,2} = Q_{1,2} + Q_{2,2} + Q_{3,2} = 1$$
$$\sum_{i=1}^{3} Q_{i,3} = Q_{1,3} + Q_{2,3} + Q_{3,3} = 1$$
(d) Write one diagonal constraint explicitly (for example, the diagonal containing $Q_{11}$, $Q_{22}$, $Q_{33}$)
$$Q_{1,1} + Q_{2,2} + Q_{3,3} \le 1$$

(e) Rewrite one row and one column constraint as squared violation terms.
- Row:
    $$(Q_{1,1} + Q_{1,2} + Q_{1,3} - 1)^2$$
- Column:
    $$(Q_{1,1} + Q_{2,1} + Q_{3,1} - 1)^2$$
(f) Construct a symbolic total violation function: $E=\sum (\text{constraint violation})^2$
$$E = E_{\text{row}} + E_{\text{col}} + E_{\text{diag}}$$
(g) Explain why does $E = 0$ correspond to a feasible solution?
- $E = 0$ corresponds to a feasible solution because $E=0$ holds if and only if every individual penalty term equals zero. This means, every row and column sum equals 1, and no two queens share a diagonal.
(h) How does this differ from solving the CSP via backtracking?
- This algebraic formulation represents the problem space discretely. Backtracking involves systematic, depth-first tree search over partial variable assignments and branch pruning.
(i) Is this closer to logical reasoning, search, or optimization? Explain briefly.
- This is closer to optimization as it converts a satisfaction problem into an objective function representing the state space. It doesn't rely on inference or searches and rather directly computes the solution.
---

#### **3. Forward Checking Simulation (Lecture 6B)**

Consider the CSP: Color three regions (A, B, C) with colors {Red, Green} such that:

- $A\neq B$
- $B\neq C$

Initial domains are ${R,G}$ for each.

We will apply **Backtracking with Forward Checking**. 

Simulate the algorithm step by step under the following ordering and submit the step-by-step trace.

- Variable order: $A\rightarrow B\rightarrow C$
- Value order: R before G

For each assignment attempt:

(a) Write the current assignment.

(b) Show the updated domains after Forward Checking.

(c) Indicate whether continue, backtrack, or solution found.

1. 
	- Current assignment: $A = \text{Red}$
	- Updated domains:
		- Constraint $A \neq B \rightarrow D(B) = \{\text{Green}\}$
		- No constraint on $C \rightarrow D(C) = \{\text{Red, Green}\}$
	- Continue
2.  
	- Current assignment: $A = \text{Red}, B = \text{Green}$
	- Updated domains:
		- Constraint $B \neq C \rightarrow D(C) = \{\text{Red}\}$
	- Continue
3. 
	- Current assignment: $A = \text{Red}, B = \text{Green}, C = \text{Red}$
	- Updated domains: 
		- $D(A) = \{\text{Red}\}, D(B) = \{\text{Green}\}, D(C) = \{\text{Red}\}$
	- Solution found.
---

#### **4. From Constraint Propagation to SAT Solving (Lecture 6C/6D)**

Revisit the region-coloring CSP from Activity 3:

- Variables: A, B, C
- Domains: {Red, Green}
- Constraints:
    - $A\neq B$
	- $B\neq C$

Now assume B=Red.

(a) Apply AC-3 reasoning to the CSP. Show how the domains of A and C change.
- Initial domains: $D(A) = \{\text{Red, Green}\}$, $D(B) = \{\text{Red}\}$, $D(C) = \{\text{Red, Green}\}$.
- Arc $(A, B)$: For $A = \text{Red}$, no value in $D(B)$ satisfies $A \neq B$. Value $\text{Red}$ is pruned from $D(A)$. Value $\text{Green}$ is supported by $B = \text{Red}$. $D(A)$ becomes $\{\text{Green}\}$.
- Arc $(C, B)$: For $C = \text{Red}$, no value in $D(B)$ satisfies $C \neq B$. Value $\text{Red}$ is pruned from $D(C)$. Value $\text{Green}$ is supported by $B = \text{Red}$. $D(C)$ becomes $\{\text{Green}\}$.
- Arcs $(B, A)$ and $(B, C)$: $B = \text{Red}$ is supported by $A = \text{Green}$ and $C = \text{Green}$. No changes.
- Result: $D(A) = \{\text{Green}\}$, $D(B) = \{\text{Red}\}$, $D(C) = \{\text{Green}\}$.
(b) Explain why AC-3 can determine these domain reductions without trying different assignments through backtracking.
- AC-3 enforces consistency through local constraint filtering. Values are pruned from a variable's domain if it lacks a valid corresponding "mirror"/assignment in an adjacent domain. This makes it so that removal of invalid values are deterministically done in polynomial time without the need for inference or branching.

Now represent the same problem using Boolean variables:   

- $A_R$: Region $A$ is Red
- $B_R$: Region $B$ is Red
- $C_R$: Region $C$ is Red

Assume each region can only be Red or Green, so $A_R= \text{False}$ means $A$ is Green, and similarly for $B$ and $C$.

(c) Write Boolean clauses that represent:

- $A\neq B \rightarrow (\neg A_R \lor \neg B_R) \land (A_R \lor B_R)$
- $B\neq C \rightarrow (\neg B_R \lor \neg C_R) \land (B_R \lor C_R)$
- $B= \text{Red} \rightarrow (B_R)$

(d) Using unit propagation, determine the values of $A_R$ and $C_R$.
1. $B_R$ is True
2. If $B_R$ is true, $(\neg A_R \lor \neg B_R)$ is false, so $(\neg A_R \lor \neg B_R) \land (A_R \lor B_R)$ being True requires $(\neg A_R \lor \neg B_R)$ to be True and thus $\neg A_R = \text{True} \rightarrow A_R = \text{False}$.
3. Similarly, the same logic applies for $C_R$, thus $C_R = \text{False}$ as well.

(e) Briefly compare AC-3 propagation and SAT unit propagation. What is similar about the reasoning process? What is different about how the constraints are represented?

Both AC-3 and SAT unit propagation are deterministic, polynomial-time constraint propagation algorithms. But they differ in constraints since AC-3 uses multi-valued variable domains and arc relationships to evaluate and support their constraint arcs. SAT unit propagation uses Boolean conjectures to represent problem spaces, performing inference through direct Boolean algebra problem reduction.