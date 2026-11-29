#### **1. Identifying a Good Use Case for Evolutionary Computation (Lecture 10A)**

Choose one real-world problem from your workplace, field, or daily life that involves searching for a good solution among many possibilities.

Examples might include:

- Scheduling
- Route planning
- Feature selection
- Resource allocation
- Tuning system parameters

Address the following:

1. Describe the problem of your choice.
	- I choose the problem of allocating my limited daily time and cognitive energy across a massive backlog of engineering tasks at work. Each week, I have to decide which tasks to tackle, in what order, and during which time blocks (e.g., high-focus morning hours versus low-energy afternoon slots), while balancing task dependencies, shifting priorities, and strict deadlines.
2. Why might this problem be hard for a traditional exact or gradient-based method?
	- Exhaustive search would be impractical because scheduling dozens of tasks across discrete time blocks creates a massive combinatorial explosion ($N!$ ordering possibilities multiplied by time-slot assignments). Gradient-based methods could not be applied because the decision variables are discrete permutations and assignments, and the objective function, balancing productivity, context-switching penalties, and cognitive fatigue, is non-differentiable and non-linear.
3. What would make this problem a possible fit for evolutionary computation?
	- Evolutionary computation fits well because it easily handles permutation and discrete scheduling representations without needing mathematical gradients. By evolving a population of candidate schedules, the algorithm could simultaneously explore different task groupings and sequences, using crossover to combine productive daily blocks and mutation to swap tasks around when constraints shifted.
4. What might a "solution" look like in this setting?
	- A candidate solution was represented as an ordered chromosome (or schedule array) mapping specific task IDs to discrete time blocks across the workweek, paired with an indicator of the cognitive effort required for each slot.
5. What would "better" versus "worse" solutions mean?
	- A "better" solution would maximize the total priority value of completed tasks, meet all hard deadlines, match high-complexity work to peak mental energy hours, and minimize context-switching between unrelated projects. A "worse" solution would possibly miss critical deadlines, schedule heavy debugging or design work during low-energy periods, or fragment focus through constant task-switching.

---

#### **2. Designing and Evaluating Delivery Route Plans (Lecture 10B)**

In this activity, you will work with a simple delivery-planning problem to see how a genetic algorithm can represent and evaluate candidate solutions.

Imagine a delivery company must decide which of six neighborhood stops to include in a morning route. Each stop has some value, but adding too many stops can make the route inefficient.

The six possible stops are: Downtown, Harbor, Midtown, University, Airport, Suburb

Use a **6-bit chromosome**, where:

- **1** means the stop is included
- **0** means the stop is not included

Example: `101100` means the route includes Downtown, Midtown, and University.

Each stop has the following value:

- Downtown = 4
- Harbor = 3
- Midtown = 5
- University = 4
- Airport = 6
- Suburb = 2

Use the following fitness rules:

- Start with the total value of all selected stops
- If more than 4 stops are included, subtract **4**
- If both **Downtown** and **Midtown** are included, add **2**
- If both **Airport** and **Suburb** are included, subtract **3**
- If **Harbor** is included without **Downtown**, subtract **2**

(a) Create **four different chromosomes** of your own. For each one, decode the selected stops and compute the final fitness score using the rules above.
1. `101110` (Downtown, Midtown, University, Airport)
    - Base value: $4 + 5 + 4 + 6 = 19$
    - Rules: Downtown + Midtown included ($+2$), Airport without Suburb ($0$), Harbor excluded ($0$).
    - **Final Fitness:** $19 + 2 = 21$
2. `111010` (Downtown, Harbor, Midtown, Airport)
    - Base value: $4 + 3 + 5 + 6 = 18$
    - Rules: Downtown + Midtown included ($+2$), Airport without Suburb ($0$), Harbor included with Downtown ($0$).
    - **Final Fitness:** $18 + 2 = 20$
3.  `010111` (Harbor, University, Airport, Suburb)
    - Base value: $3 + 4 + 6 + 2 = 15$
    - Rules: Downtown + Midtown excluded ($0$), Airport + Suburb both included ($-3$), Harbor included without Downtown ($-2$).
    - **Final Fitness:** $15 - 3 - 2 = 10$
4.  `111110` (Downtown, Harbor, Midtown, University, Airport)
    - Base value: $4 + 3 + 5 + 4 + 6 = 22$
    - Rules: 5 stops ($-4$ penalty), Downtown + Midtown included ($+2$), Airport without Suburb ($0$), Harbor included with Downtown ($0$).
    - **Final Fitness:** $22 - 4 + 2 = 20$

(b) After evaluating all four candidates, determine:

- which route is the strongest
	- Candidate 1 with a fitness of 21.
- which route is the weakest
	- Candidate 3 with a fitness of 10.
- which two routes would be more likely to be selected in a genetic algorithm
	- Candidate 1 and either Candidate 2 or Candidate 4, as they held the highest fitness scores in the population.

(c) Write a short reflection explaining what this activity shows about how candidate solutions are represented and how fitness functions can reward or penalize different choices.
- This demonstrated how a compact binary chromosome can cleanly encode combinatorial decisions into a fixed-length structure for genetic operators. It also showed that fitness functions do more than sum independent values since they also embed domain constraints, construct synergies (Downtown and Midtown bonus), and assign penalties. The fitness landscape actively guides the search away from inefficient combinations without needing hard-coded rules in the crossover or mutation steps.

---

#### **3. Simulating One Generation of a Genetic Algorithm for Feature Selection (Lecture 10C/D)**

In this activity, you will simulate one generation of a genetic algorithm in a **feature selection** setting. You will apply selection, crossover, and mutation, then analyze what the results suggest about evolutionary optimization in practice.

Suppose you are building a predictive model and must choose which features to include.

We have **6 candidate features with respective costs**:

- F1 = Age = 2
- F2 = Income = 3
- F3 = Account Balance = 2
- F4 = Credit History Length = 4
- F5 = Number of Late Payments = 1
- F6 = ZIP Code = 2

Each chromosome is a 6-bit string, where:

- **1** means the feature is included
- **0** means the feature is excluded

For example, **101100** means include **F1, F3, and F4**.

The objective is to **minimize** fitness.

**Lower fitness = better solution.**

**Fitness = Total feature cost + redundancy penalty**

For redundancy penalties:

- **+2** if **F1 and F3** are both selected
- **+1** if **F2 and F6** are both selected

Use the following initial population:

A = 101100

B = 111000

C = 010111

D = 100110

(a) Examine the initial population

- Rank the four chromosomes from **lowest fitness** to **highest fitness**.
	- D (7), B (9), A (10), C (11).
- Identify the **best** and **worst** chromosome in the initial population.
	- D was the best chromosome, and C was the worst.
- Briefly comment on whether the best solution uses the fewest features.
	- The best solution (D) used 3 features, which tied with A and B for the fewest features. It outperformed A and B because it avoided the expensive F1+F3 redundancy penalty and included the low-cost feature F5.

(b) Use the following selection rule and write both parent pairs clearly.

- **Parent Pair 1** = the two chromosomes with the **lowest** fitness
	- D (`100110`) and B (`111000`)
- **Parent Pair 2** = the chromosome with the **lowest** fitness and the chromosome with the **highest** fitness
	- D (`100110`) and C (`010111`)

(c) Apply **single-point crossover after the third bit** to each parent pair. This should produce four offspring total.
- From Parent Pair 1 (`100|110` x `111|000`):
    - Offspring 1: `100000`
    - Offspring 2: `111110`
- From Parent Pair 2 (`100|110` x `010|111`):
    - Offspring 3: `100111`
    - Offspring 4: `010110`

(d) Apply mutation using the following rule and write the final mutated offspring clearly.

- For **Offspring 1** and **Offspring 3**, flip the **last bit**
	- Offspring 1: **`100001`**
	- Offspring 2: **`101110`
- For **Offspring 2** and **Offspring 4**, flip the **second bit**    
	- Offspring 3: **`100110`**
	- Offspring 4: **`000110`**

(e) For each final offspring:

- List the selected features
- Compute its fitness using the fitness function above
- Determine whether it is better than both parents, between the two parents, or worse than both parents

- Offspring 1 (`100001`):
    - Selected features: F1, F6
    - Fitness: Base cost ($2 + 2 = 4$) + Penalty ($0$) = 4
    - Better than both parents (D = 7, B = 9).
- Offspring 2 (`101110`):
    - Selected features: F1, F3, F4, F5
    - Fitness: Base cost ($2 + 2 + 4 + 1 = 9$) + Penalty (F1 & F3 = $+2$) = 11
    - Worse than both parents (D = 7, B = 9).
- Offspring 3 (`100110`):
    - Selected features: F1, F4, F5
    - Fitness: Base cost ($2 + 4 + 1 = 7$) + Penalty ($0$) = 7
    - Equal to the best parent D (7) and better than parent C (11).
- Offspring 4 (`000110`):
    - Selected features: F4, F5
    - Fitness: Base cost ($4 + 1 = 5$) + Penalty ($0$) = 5
    - Better than both parents (D = 7, C = 11).

(f) Reflect on the search behavior:

- How did parent selection influence the offspring that were produced?
	- Prioritizing D in both pairs anchored the offspring around D's low-cost building blocks (`100` in the first half and `110` in the second half), while pairing with C in Pair 2 preserved genetic diversity (such as the leading `0` in the first bit).
- What did crossover contribute in this example?
	- Crossover recombined the sparse prefix of D (`100`) with the sparse suffix of B (`000`) to create a minimal subset in Offspring 1, and combined C's `010` prefix with D's `110` suffix to strip out C's redundant F6 feature in Offspring 4.
- What did mutation change that crossover alone could not change?
	- Crossover could only shuffle existing bit patterns at the split point, whereas mutation modified internal bits directly. Flipping the second bit in Offspring 4 turned `010110` into `000110`, eliminating F2 (cost 3) and producing a highly fit two-feature solution (fitness 5). Similarly, flipping the last bit of Offspring 3 reverted `100111` back to `100110`, removing F6.
- Did the offspring appear to move the search toward **lower-cost, less redundant** subsets?
	- Yes, the average and minimum fitness improved substantially. The population's best fitness dropped from 7 down to 4 (Offspring 1) and 5 (Offspring 4), and three of the four offspring completely avoided redundancy penalties.
- What does this example suggest about the trade-off between **exploration** and **exploitation**?
	- Parent Pair 1 emphasized exploitation by recombining the two top performers, which yielded both the best overall child (Offspring 1, fitness 4) and a degraded child (Offspring 2, fitness 11). Parent Pair 2 balanced exploration by including the worst chromosome (C), allowing C's excluded-F1 gene (`0` at bit 1) to survive and contribute to Offspring 4 (fitness 5).
- In a real feature selection problem with dozens or hundreds of candidate features, why might exact search be impractical?
	- With $N$ candidate features, an exact search must evaluate $2^N$ subsets. At $N = 100$, $2^{100} \approx 1.26 \times 10^{30}$ subsets exist, making exhaustive evaluation impossible when each evaluation requires training and validating a machine learning model.
- Why might an evolutionary method still be useful even if it does not guarantee the globally best subset?
	- Even without a global optimality guarantee, evolutionary algorithms rapidly prune high-cost, redundant features and converge to near-optimal feature subsets within a fixed budget of model evaluations.
- What practical trade-off does this activity illustrate, such as:
    - solution quality vs. computation time
    - diversity vs. convergence speed
    - exactness vs. scalability
	- This activity highlighted the trade-off between exactness vs. scalability and  solution quality vs. computation time by showing the sacrifices between the guarantee of finding the absolute global minimum in exchange for a scalable search that quickly finds high-performing subsets.