#### **1. One-Hop Message Passing with a GCN (Lecture 12A/12B)**

You are working on a social platform. Each user is represented as a node with simple profile features, such as age, interests, etc., and friendships are represented as edges. Your goal is to use a simple Graph Convolutional Network (GCN) layer to update users' feature representations. 

(a) Set up a toy graph and features

Build a mini social graph and visualize it.

```python
import numpy as np
import networkx as nx
import matplotlib.pyplot as plt

# 1. Create a small undirected graph representing friendship network
G = nx.Graph()
G.add_edges_from([(0,1),(1,2),(2,3),(3,4),(4,5),(1,5),(0,2)])

# 2. Visualize the graph  
nx.draw(G, with_labels=True, node_color='skyblue', node_size=700)
plt.title("Mini Social Network")
plt.show()

# 3. Node features (each user has two interest scores [tech interest, art interest])   
X = np.array([
		[1.0, 0.0],   # user 0: strongly tech-oriented
		[0.9, 0.1],
		[0.8, 0.2],
		[0.2, 0.9],   # user 3: strongly art-oriented
		[0.1, 1.0],
		[0.3, 0.8]
		])
		
# 4. Adjancency matrix   
A = nx.to_numpy_array(G)   
print("Adjacency matrix:\n", A)
```

(b) Implement a one-layer GCN

Write a Python function `gcn_layer(X,A,W)` that performs a single GCN layer operation, following this mathematical rule:

H=ReLU⁡(D~−12A~D~−12XW),  
where

- - A~=A+I adds self-loops
    - D~ is the degree matrix of A~
    - W is a learnable weight matrix

```python
# (b) One-layer GCN
def gcn_layer(X, A, W):
    A_hat = A + np.eye(A.shape[0])
    D_inv_sqrt = np.diag(np.sum(A_hat, axis=1) ** -0.5)
    H = np.maximum(0, D_inv_sqrt @ A_hat @ D_inv_sqrt @ X @ W)
    return H

# Identity weights preserve the [tech, art] basis for direct visual comparison
W = np.eye(2)
H = gcn_layer(X, A, W)
print("\nUpdated node embeddings (H):\n", np.round(H, 4))
```

(c) Visualization

Now you have the new embeddings H, let's visualize them to see how similar nodes move close together in feature space. Plot the new node positions. What do you observe in your plot

- Do friends appear closer together?
- How has the GCN "smoothed" their features?

```python
# (c) Plot original features (X) vs. updated embeddings (H)
plt.figure(figsize=(7, 5))
plt.scatter(X[:, 0], X[:, 1], color="gray", alpha=0.5, label="Original (X)")
plt.scatter(H[:, 0], H[:, 1], color="dodgerblue", s=80, label="After 1 GCN Layer (H)")

for i in range(len(X)):
    plt.annotate(f"U{i}", (X[i, 0], X[i, 1]), textcoords="offset points", xytext=(-12, 5), color="gray")
    plt.annotate(f"U{i}", (H[i, 0], H[i, 1]), textcoords="offset points", xytext=(6, 5), color="navy")
    plt.arrow(
        X[i, 0], X[i, 1],
        H[i, 0] - X[i, 0], H[i, 1] - X[i, 1],
        color="lightgray", length_includes_head=True, head_width=0.015
    )

plt.xlabel("Tech Interest")
plt.ylabel("Art Interest")
plt.title("Node Embeddings Before vs. After One GCN Layer")
plt.legend()
plt.grid(True, linestyle="--", alpha=0.4)
plt.show()
```


(d) Write a short response addressing the following questions:

- What happens to node features after one GNC layer?
	- Each node undergoes one-hop neighborhood aggregation (message passing). Its new embedding is a degree-normalized weighted average of its own feature vector and its direct neighbors' vectors. A linear projection ($W$) and a $\operatorname{ReLU}$ non-linearity then finish the update.
- Why do we add self-loops?
	- Standard multiplication ($AX$) sums only neighbor features and drops the node's own signal. Adding the identity matrix ($\tilde{A} = A + I$) keeps the node's existing representation in the aggregation.
- What would stacking more layers do?
	- Stacking $k$ layers expands each node's receptive field to its $k$-hop neighborhood. Pushing the depth too far causes over-smoothing. Node representations converge toward nearly identical vectors, erasing local distinctions.
- Where else could GNNs be applied other than social graphs?
	- Molecular chemistry: Atoms as nodes and bonds as edges for drug discovery and property prediction.
	- Recommender systems: Bipartite user-item interaction graphs.
	- Transportation networks: Road segments or intersections as nodes for traffic and ETA forecasting.
	- Fraud detection and knowledge graphs: Entities linked by transactions or semantic relations.

---

#### **2. Exploring Self-Attention by Hand and in Code (Lecture 12C)**

In this activity, you will build intuition for how a transformer uses self-attention to decide which tokens to focus on when forming context-aware representations.

Use the short sentence: "The cat chased the mouse"

Treat each word as a token. Your task is to simulate a very small self-attention step for one token and then reflect on what the result means.

(a) Conceptual setup

Choose the token **“chased”** as the query token. Then answer:

- Which other tokens should "chased" pay the most attention to, and why?
	- `"cat"` and `"mouse"`. `"chased"` is a transitive verb. It relies on its grammatical subject (`"cat"`, the **agent**) and direct object (`"mouse"`, the **patient**) to anchor the action.
- Which token should receive the least attention, and why?
	- `"The"` and `"the"`. Both are definite articles (determiners). They specify definiteness for their adjacent nouns, but they carry minimal semantic weight for the verb itself.
- In plain language, what information is the model trying to gather when it attends from "chased" to other words?
	- The model is resolving predicate-argument structure. It identifies who performed the action and who received it. That context shifts `"chased"` from a generic verb into a specific event representation.

(b) Mini-attention table

Create a simple table with these columns:

- Token
- Relevance to "chased" (low / medium / high)
- Why

Use all five tokens:

- The
- cat
- chased
- the
- mouse

You do **not** need to compute exact neural network values yet. Just assign intuitive relevance scores.

| **Token** | **Relevance to "chased"** | **Why**                                                                         |
| --------- | ------------------------- | ------------------------------------------------------------------------------- |
| The       | Low                       | Modifies  `"cat"`. Also adds a little semantic context to the verb.             |
| cat       | High                      | Grammatical subject (agent) performing the action.                              |
| chased    | Medium                    | Self-token; preserves the core lexical identity of the verb.                    |
| the       | Low                       | Definite article modifying `"mouse"`; adds little semantic context to the verb. |
| mouse     | High                      | Direct object receiving the action.                                             |

(c) Small numeric version

Now assign made-up attention weights from "chased" to each token so they sum to 1. For example, something like:

- The ⟶ 0.05
- cat ⟶ 0.30
- chased ⟶ 0.10
- the ⟶ 0.05
- mouse ⟶ 0.50

Then answer:

- Why should the weights sum to 1?
- What does a larger weight mean?
- If “mouse” gets the highest weight, what does that suggest about the contextual meaning of “chased”?

(d) Short coding task

Write a small Python script that:

- stores the tokens in a list
- stores your attention weights in a list
- prints each token with its weight
- identifies the token with the highest attention weight

```python
 python 
  
tokens = ["The", "cat", "chased", "the", "mouse"]
# TODO: Assign attention weights (must sum to 1)
weights = [...]

# Print token and weight
for token, weight in zip(tokens, weights):
	print(token, ":", weight)
	
# TODO: Find the most attended token
# Hint: use max() and index() 
```

(e) Answer in 3-5 sentences: How does self-attention help a transformer build meaning differently from simply reading words one at a time

(f) (optional) Repeat the same process for the token **"cat"** instead of **"chased"** and compare how the attention pattern changes.

---

#### **3. Understanding and Applying Foundation Models (Lecture 12D)**

Transformers provide the architecture behind many modern foundation models. Through pretraining on large and diverse datasets, these models learn general-purpose representations that can be adapted to a variety of downstream tasks.

(a) Understanding Foundation Models

- What is the difference between a Transformer architecture and a foundation model?
- Why is pretraining important for foundation models?
- How can one pretrained model be used for multiple tasks?

(b) Applying Foundation Models

Suppose you have access to a pretrained language model and want to use it for the following tasks:

1. Classifying scientific articles by research topic
2. Summarizing long documents
3. Answering questions based on an organization's internal documents

Choose one task and answer:

- How would you use the pretrained model to accomplish this task?
- Which approach would you start with - prompting, find-tuning, or retrieval-augmented generation (RAG) - and why?
- What is one limitation or challenge you might encounter?


