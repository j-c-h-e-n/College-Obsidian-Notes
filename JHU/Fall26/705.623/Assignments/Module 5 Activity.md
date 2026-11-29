#### **1. Intelligent Smoke Detection (Lecture 5A/5B)**

An engineering team is building a probabilistic monitoring system for a smart building. 

There are four variables.

- F = Fire
- S = Smoke
- A = Alarm
- W = Sprinkler

Here is the structure:   ![[Module 5 - Lecture 5AB - Activity graph.png]]

(a) Write the factorized joint distribution implied by this directed acyclic graph (DAG).
- $P(F, W, S, A) = P(F)P(W|F)P(S|F)P(A|F,S)$ 

(b) Using the Bayes’ rule idea from Lecture 5A, explain what it means to compute P(F = True | A = True). What is the evidence, and what belief is being updated?
- $P(A|B) = \frac{P(B|A)P(A)}{P(B)} \rightarrow P(F=True|A=True)=\frac{P(A=True|F=True)P(F=True)}{P(A=True)}$ 
- The prior belief that a fire is active, $P(F=True)$, is updated to the posterior probability $P(F=True|A=True)$ given that the alarm has triggered.

(c) State two conditional independence relationships implied by the graph.
- W (sprinkler) and S (smoke) are conditionally independent given F (fire). 
- W (sprinkler) and A (alarm) are conditionally independent given F (fire).

(d) Assume all variables are binary:
- How many parameters are needed for the full joint distribution?
	- 15. $2^n - 1 \rightarrow 2^4 - 1 = 15$ 
- How many parameters are needed under the Bayesian network factorization?
	- 9. $P(F)$: 1, $P(W|F)$: 2, $P(S|F)$: 2, $P(A|F,S)$: 4 
- What is the computational implication?
	- It seems that allocation parameters based on a full joint distribution is an exponential computation while parameters for a Bayesian network factorization is based on how many parents a node has. This drastically reduces the computation needed.

(e) In 3-4 sentences, explain why probabilistic model may be more useful than a deterministic rule-based system for intelligent smoke detection.
- A probabilistic model may be more useful since it works off of probability, which can model the uncertain nature of environments and can take action based on partial evidence. A deterministic rule-based system requires non-refutable facts from the environment before any action is taken. This can result in late responses to actual crises due to being unable to account for uncertainty.

---

#### **2. Exact Inference with VE vs. JT (Lecture 5C)**

You are given a small Bayesian network (Sprinkler model) with binary variables. Both VE and JT algorithms compute exact posterior probabilities. 

![[Module 5 - Lecture 5C - Activity graph.png]]

A query of interest is: P(R | W = true).

Below are two simplified Python-style pseudocode implementations.

```python
# Variable Elimination
def variable_elimination(BN, query, evidence, order):         
	factors = initialize_factors(BN)    
	factors = restrict_evidence(factors, evidence)    
	for var in order:      
		related = [f for f in factors if var in f.scope]      
		product = multiply(related)      
		summed = sum_out(product, var)      
		factors = [f for f in factors if var not in f.scope] + [summed]
		 
	result = normalize(multiply(factors))
	return marginalize(result, query)
```

```python
# Junction Tree Inference
def junction_tree_inference(BN, query, evidence):    
	JT = build_junction_tree(BN)    
	assign_evidence(JT, evidence)    
	calibrate(JT)  # inward + outward message passing    
	clique = find_clique_containing(JT, query)    
	return marginalize(clique.belief, query)
```

Carefully read both implementations and answer the following:

1. Explain how each algorithm computes the posterior.
	- Variable elimination computes $P(R|W=true)$ through dynamic programming. The evidence is assumedly $W = true$ so `restrict_evidence` likely filters the `factors` variable to only contain factors that contain $W = true$. Then, the loop removes all variables that are not in the query, $P(R|W=true)$, such as $C$ and $S$. Once all extraneous variables are removed, only factors that contain $R$ are left. These remaining factors are multiplied together and then normalized to 1.
	- The Junction Tree computes $P(R|W= true)$ by transforming the graph into a tree. The tree is built at `build_junction_tree` then $W = true$ is assigned inside any junction that contains $W$. `calibrate` seems to synchronize the tree, where each junction's beliefs are updated through inward and outward message passing. Then `find_clique_containing` finds all cliques/junctions that contain $R$. Then these cliques are marginalized and returned.
2. Identify where summation occurs in each method.
    - VE has summation done in `sum_out(product, var)`. Additional summation is done during marginalization.
    - Junction Tree has summation done in `calibrate(JT)` during message passing.
3. Identify where multiplication occurs in each method. Additional summation is done during marginalization.
    
4. Explain why Variable Elimination must be repeated for each new query, while Junction Tree does not.
	- VE has to recompute for every variable inside order as the modifications to the main structure, `factors`, are not saved. Calculations are bespoke for each variable. The Junction Tree maintains a global state where updates to cliques/junctions are reflected in the tree structure itself.
    
5. Compare the computational trade-offs between the two approaches.
	- VE uses bespoke computation for each variable in the set and throws it away after every loop. Every subsequent variable must be calculated from scratch again. Junction tree maintains a global state and so computation is preserved as they occur.
		
6. Based on your understanding, describe one scenario where VE would be preferable, and one where JT would be preferable.
    - VE would be preferable for a simple problem just like the smart smoke detection outlined earlier. This is because VE has to perform queries and computations for every single variable, but when the situation only has a single variable that it must query, $P(Fire)$, it makes the calculation much quicker and straightforward.
    - A diagnosis situation would make the JT much more preferable. It can solve for the probabilities of multiple potential possibilities at once without having to re-run a bespoke check for every single possibility. A diagnosis situation can be anything related to medical, mechanical, or debugging where multiple different conclusions could be reached.

Focus on reasoning and clarity rather than code syntax.

---

#### **3. Estimating a Posterior by Rejection Sampling (Lecture 5D)**

This activity illustrates the main idea of approximate inference: we estimate a posterior probability from samples rather than computing all probability sums exactly.

Consider a small Bayesian Network with three binary variables:

- Disease (D)
- Test (T)
- Symptom (S)

Assume the network structure is:

- Disease -> Test
- Disease -> Symptom

This means Test and Symptom are conditionally independent given Disease.

Given Probabilities:

- P(D = true) = 0.05
- P(T = positive | D = true) = 0.9
- P(T = positive | D = false) = 0.1
- P(S = true | D = true) = 0.8
- P(S = true | D = false) = 0.2

Your goal is to estimate P(D = true ∣ T = positive, S = true).

Instead of computing it exactly using Variable Elimination, you will approximate it using sampling.

Write a short Python script that:

1. Randomly samples **Disease** from its prior.
2. Samples **Test** and **Symptom** conditioned on Disease.
3. Keeps only samples where T = positive and S = true
4. Estimates the posterior using:  
    ![[image-6.png]]
    

**Note**: This procedure is equivalent to **rejection sampling.** We generate full samples from the prior and reject those that do not match the evidence.

Run the simulation with the following number of samples respectively. 

- 100 samples
- 1,000 samples
- 10,000 samples

Report a small table with number of samples, kept samples, and estimated posterior. Observe how the estimate changes as the sample size increases.

Briefly explain the followings:

```python
# This script was written with AI
import random

def rejection_sampling(num_samples: int, seed: int = 42) -> tuple[int, int, float]:
    random.seed(seed)
    kept_total = 0
    kept_d_true = 0

    for _ in range(num_samples):
        # 1. Sample Disease from prior: P(D = True) = 0.05
        d = random.random() < 0.05

        # 2. Sample Test and Symptom conditioned on Disease
        p_t = 0.9 if d else 0.1
        t = random.random() < p_t

        p_s = 0.8 if d else 0.2
        s = random.random() < p_s

        # 3. Filter by evidence: T = positive and S = true
        if t and s:
            kept_total += 1
            if d:
                kept_d_true += 1

    # 4. Estimate posterior probability
    estimate = (kept_d_true / kept_total) if kept_total > 0 else 0.0
    return kept_total, kept_d_true, estimate

if __name__ == "__main__":
    for n in [100, 1000, 10000]:
        kept, d_true, p_hat = rejection_sampling(n)
        print(f"N={n}: Kept={kept}, Kept(D=true)={d_true}, P_hat={p_hat:.4f}")
```
```
N=100: Kept=3, Kept(D=true)=2, P_hat=0.6667
N=1000: Kept=45, Kept(D=true)=25, P_hat=0.5556
N=10000: Kept=548, Kept(D=true)=349, P_hat=0.6369
```

- Why is this considered approximate inference rather than exact inference?
	- This is because pseudo-random values are created from the priors, then conditional probabilities are calculated based on random distributions as well. Finally, an estimation is made based on pseudo-random values, offering a good approximation. 
	
- What happens to the variance of the estimate as sample size increases?
	- As sample size increases, the variance of the estimate follows the central limit theorem, resulting in the relationship that the variance of the estimator is inversely proportional to the number of accepted samples.
	
- Why this approach scales better than exact inference in large networks?
	- This approach is an approximation, it trades compute complexity for accuracy. In this case, computation is linear based on the number of nodes and edges, $O(|V|+|E|)$, whereas VE and Junction Tree algorithms scale exponentially. This results in a favorable compute for large networks.
	
- What is one limitation of rejection sampling when evidence is rare?
	- When evidence is rare, the acceptance rate becomes incredibly low where `kept_total` approaches 0. This makes it so that there needs to be a massive sample size to be able to create an effective estimate.