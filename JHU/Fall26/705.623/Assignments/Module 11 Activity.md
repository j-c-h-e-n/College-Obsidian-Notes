#### **1. Exploring Meaning in Latent Space (Anytime/Lecture 11A)**

This activity is meant to build intuition for **latent representations**: internal vector spaces in which models organize useful structure in data. In this activity, you will explore how a model can represent sentence meaning in a latent vector space. Rather than comparing sentences only by their words literally, you will examine how embeddings place semantically related sentences closer together in that space.

(a) What does it mean for two sentences to have similar meaning? Write down two or three ideas before continuing to the next step.
1. Two sentences describe the same events but can have slightly different phrasings or perspectives.
2. The two sentences both describe similar domains where their meanings lie in the same region of the embedded space.

(b) Consider the six sentences below:

- The dog barked loudly.
- A loud noise came from the dog.
- She baked a cake.
- He cooked dinner.
- The sky is blue.
- The clouds are dark.

Group the sentences into pairs or small sets that you believe are most semantically similar. For each grouping, write 1–2 sentences explaining your reasoning.

- (The dog barked loudly) and (A loud noise came from the dog): These are most similar due to their descriptions of the same event but just in a different phrasing.
- (She baked a cake) and (He cooked dinner): Both have the same domain of expression (food-related). What they are describing in specifics are different, and the subjects are different too.
- (The sky is blue) and (The clouds are dark): Both describe the state of the atmosphere, albeit in contrasting statements.

(c) Encode each sentence using a sentence embedding model such as SentenceTransformers, spaCy, or another embedding tool to encode each sentence as a vector.

As you do this, keep in mind that each vector represents the sentence as a point in a learned feature space, often called a **latent space**.

```python
from sentence_transformers import SentenceTransformer
from sklearn.metrics.pairwise import cosine_similarity
import numpy as np

sentences = [
    "The dog barked loudly.",          # S1
    "A loud noise came from the dog.", # S2
    "She baked a cake.",               # S3
    "He cooked dinner.",               # S4
    "The sky is blue.",                # S5
    "The clouds are dark."             # S6
]

model = SentenceTransformer("all-MiniLM-L6-v2")
embeddings = model.encode(sentences, normalize_embeddings=True)
sim_matrix = cosine_similarity(embeddings)
print(np.round(sim_matrix, 2))
```

Then complete the following:

- Compute the cosine similarity for all sentence pairs and present the results as a **6 × 6 similarity matrix**.
	- $$\mathbf{S} = \begin{bmatrix} 1. & 0.72 & 0.07 & 0.12 & -0.05 & 0.04 \\ 0.72 & 1. & 0.14 & 0.19 & 0.04 & 0.09 \\ 0.07 & 0.14 & 1. & 0.4 & 0.11 & 0.19 \\ 0.12 & 0.19 & 0.4 & 1. & 0.11 & 0.12 \\ -0.05 & 0.04 & 0.11 & 0.11 & 1. & 0.43 \\ 0.04 & 0.09 & 0.19 & 0.12 & 0.43 & 1. \end{bmatrix}$$
- Identify which pair has the highest similarity score and which pair has the lowest similarity score.
	- Highest pair: $(S_1, S_2)$ at `0.72`, lowest pair: $(S_1, S_4)$ at `-0.05`.
- Compare your findings with your initial intuition in Step (b).
	- Our matchings were accurate, where $(S_1, S_2)$ had `0.72`, $(S_3, S_4)$ had `0.4`, and $(S_5, S_6)$ had `0.43`. No other pairings had higher similarity scores.

(d) Write a short response addressing the following questions:

- What does it mean when two sentences are close together in the embedding space?
	- A small angle between vectors on the unit hypersphere, which means the encoder activated similar semantic features.
- What kinds of meaning seem to be captured well?
	- Paraphrases, synonyms, and broad topics/domains.
- What kinds of meaning or nuance may not be captured as well?
	- Negation and antonyms since $S_5$ (blue sky) and $S_6$ (dark clouds) describe opposite weather but scored `0.43` because they share words about the atmosphere.

(e) Reduce the sentence embeddings to two dimensions using PCA or t-SNE and create a simple scatter plot to observe clustering patterns. (Ref: [https://builtin.com/data-science/tsne-pythonLinks to an external site.](https://builtin.com/data-science/tsne-python))
```python
import matplotlib.pyplot as plt
from sklearn.decomposition import PCA

coords = PCA(n_components=2).fit_transform(embeddings)

plt.figure(figsize=(6, 4))
plt.scatter(coords[:, 0], coords[:, 1])
for i, label in enumerate(["S1", "S2", "S3", "S4", "S5", "S6"]):
    plt.annotate(f"{label}: {sentences[i]}", (coords[i, 0] + 0.02, coords[i, 1] + 0.02), fontsize=8)
plt.xlabel("PC1")
plt.ylabel("PC2")
plt.title("2D PCA of Sentence Embeddings")
plt.show()
```
![[Pasted image 20261115212041.png]]
Then explain what the visualization suggests about how the model organizes meaning.
- The plot separates the six points into three clear clusters matching our pairs, showing that the top principal components align with high-level topic boundaries.

---

#### **2. Autoencoders: Latent Space in Action (Lecture 11B)**

In this activity, you will train or inspect a very small autoencoder and then reason about what its latent representation is learning. You will also compare that behavior to the idea of a variational autoencoder, where the latent space is modeled probabilistically rather than deterministically. Autoencoders aim to compress data into a lower-dimensional code and then reconstruct it, while VAEs add a probabilistic latent model and optimize a reconstruction term together with a KL regularization term.

Use the small dataset below: 

X={[1,2],[2,3],[3,4],[4,5]}

Assume a 2-to-1-to-2 autoencoder:

- encoder: maps each 2D input to a 1D latent value z
- decoder: maps z back to a 2D reconstruction x^

You may do this in Python, Excel, or by hand for a few examples.

(a) Train or inspect a simple autoencoder

Use this simple linear example:

- Encoder: z=0.5x1+0.5x2
- Decoder: x1^=0.6z, x2^=0.4z

Compute: 

- the latent code z
- the reconstruction x^
- the reconstruction error for at least two input points - You may use mean squared error MSE=12∑i(xi−x^i)2

Using $z = 0.5x_1 + 0.5x_2$, $\hat{\mathbf{x}} = [0.6z, 0.4z]$, and $\text{MSE} = \frac{1}{2}\sum_{i=1}^2 (x_i - \hat{x}_i)^2$:
- $[1, 2] \rightarrow z = 1.5 \rightarrow \hat{\mathbf{x}} = [0.9, 0.6] \rightarrow \text{MSE} = \frac{1}{2}(0.1^2 + 1.4^2) = 0.985$
- $[2, 3] \rightarrow z = 2.5 \rightarrow \hat{\mathbf{x}} = [1.5, 1.0] \rightarrow \text{MSE} = \frac{1}{2}(0.5^2 + 2.0^2) = 2.125$
- $[3, 4] \rightarrow z = 3.5 \rightarrow \hat{\mathbf{x}} = [2.1, 1.4] \rightarrow \text{MSE} = \frac{1}{2}(0.9^2 + 2.6^2) = 3.785$
- $[4, 5] \rightarrow z = 4.5 \rightarrow \hat{\mathbf{x}} = [2.7, 1.8] \rightarrow \text{MSE} = \frac{1}{2}(1.3^2 + 3.2^2) = 5.965$

(b) Interpret the latent representation

Based on your results, explain in 3–5 sentences:

- What information the 1D latent variable seems to preserve
- What information is lost by compressing from 2D to 1D
- Why reconstruction cannot be perfect in such a narrow bottleneck

- The 1D code $z = 0.5(x_1 + x_2)$ preserves the mean magnitude and ordering of the inputs along $[0.5, 0.5]^\top$. Compressing $\mathbb{R}^2 \to \mathbb{R}^1$ throws away the orthogonal direction, losing the coordinate offset $x_2 - x_1 = 1$ and collapsing any points with the same sum to $z$. Zero reconstruction error is impossible because a rank-1 bottleneck cannot invert 2D points, and the bias-free decoder forces $\hat{x}_1$ to exceed $\hat{x}_2$ while the true data has $x_2$ greater than $x_1$.

(c) Connect to the VAE idea

Now suppose this were a **variational autoencoder** instead of a standard autoencoder.

Briefly answer:

- In a VAE, what additional quantities are produced by the encoder besides a latent value?
	- Mean $\mu(\mathbf{x})$ and log-variance $\log \sigma^2(\mathbf{x})$ parameterizing $q_\phi(z \mid \mathbf{x})$, sampled via the reparameterization trick $z = \mu + \sigma \epsilon$ with $\epsilon \sim \mathcal{N}(0, 1)$.
- What does the KL term encourage?
	- Regularizes $q_\phi(z \mid \mathbf{x})$ toward the prior $p(z) = \mathcal{N}(0, 1)$, stopping the encoder from collapsing posteriors into isolated point masses ($\sigma \to 0$).
- Why is a VAE better suited than a vanilla AE for sampling new data points from the latent space?
	- Vanilla AEs leave empty gaps between encoded clusters where decoding breaks down. The KL term forces posteriors to overlap within the unit Gaussian prior, creating a continuous latent space where any $z \sim \mathcal{N}(0, 1)$ decodes into a coherent sample.

(d) (optional) If you implement the model in Python, change the latent dimension from 1 to 2 and comment on whether reconstruction improves and why.
- Expanding $d_z$ from 1 to 2 removes the bottleneck. Full-rank $2 \times 2$ encoder and decoder matrices can learn $\mathbf{W}_{\text{dec}}\mathbf{W}_{\text{enc}} = \mathbf{I}_2$, dropping MSE to `0.0`, though the network just learns an identity map instead of compressing structure.

---

#### **3. Exploring GAN Behavior on 2D Data (Lecture 11C)**

In this activity, you will explore how a Generative Adversarial Network (GAN) learns to imitate a data distribution.

A GAN consists of:

- a **generator** that produces fake samples from random noise
- a **discriminator** that tries to distinguish real from fake

The generator is not given the true pattern. Instead, it improves by trying to fool the discriminator. This adversarial setup makes GANs powerful—but also difficult to train, often leading to instability or **mode collapse**.

You are given a set of 2D points sampled from a simple pattern. Your goal is to train a GAN so that the generator produces new points that resemble this pattern. A successful result means generated points match the overall shape of the real data. A failure may show scattered or noisy outputs or missing parts of the distribution (**mode collapse**).

(a) Generate a toy dataset

Choose one of the following datasets:

Option A — Two Gaussian Clusters

```python
 python 
  
import numpy as np

n = 250
cluster1 = np.random.randn(n, 2) + [-2, 0]
cluster2 = np.random.randn(n, 2) + [2, 0]
data = np.vstack([cluster1, cluster2])
```

Option B — Ring (Circle)

```python
 python 
  
import numpy as np

n = 500
theta = np.random.uniform(0, 2*np.pi, n)
r = 2 + 0.1 * np.random.randn(n)

x = r * np.cos(theta)
y = r * np.sin(theta)

data = np.stack([x, y], axis=1)
```

Option C — Two Moons

```python
 python 
  
from sklearn.datasets import make_moons

data, _ = make_moons(n_samples=500, noise=0.1)
```

Visualize your dataset

```python
 python 
  
import matplotlib.pyplot as plt

plt.scatter(data[:,0], data[:,1], alpha=0.5)
plt.title("Toy Dataset")
plt.show()
```

(b) Train a Simple GAN

Use a small GAN with:

- generator: noise → 2D point
- discriminator: 2D point → real/fake

Keep the model simple.

```python
import numpy as np
import torch
import torch.nn as nn
import matplotlib.pyplot as plt
from sklearn.datasets import make_moons

# (a) Option B: Ring (Circle)
n = 500
theta = np.random.uniform(0, 2*np.pi, n)
r = 2 + 0.1 * np.random.randn(n)
x = r * np.cos(theta)
y = r * np.sin(theta)
data = np.stack([x, y], axis=1)
real_data = torch.tensor(data, dtype=torch.float32) 

# (b) Generator & Discriminator
G = nn.Sequential(nn.Linear(2, 16), nn.ReLU(), nn.Linear(16, 16), nn.ReLU(), nn.Linear(16, 2))
D = nn.Sequential(nn.Linear(2, 16), nn.ReLU(), nn.Linear(16, 16), nn.ReLU(), nn.Linear(16, 1), nn.Sigmoid())
opt_G = torch.optim.Adam(G.parameters(), lr=0.005)
opt_D = torch.optim.Adam(D.parameters(), lr=0.005)
criterion = nn.BCELoss()
for epoch in range(1000):
    idx = torch.randint(0, len(real_data), (100,))
    real_batch = real_data[idx]
    fake_batch = G(torch.randn(100, 2))
    
    # Update D
    opt_D.zero_grad()
    loss_D = criterion(D(real_batch), torch.ones(100, 1)) + \
             criterion(D(fake_batch.detach()), torch.zeros(100, 1))
    loss_D.backward()
    opt_D.step()

    # Update G
    opt_G.zero_grad()
    loss_G = criterion(D(fake_batch), torch.ones(100, 1))
    loss_G.backward()
    opt_G.step()

# (c) Plot Real vs. Generated

with torch.no_grad():
    generated = G(torch.randn(500, 2)).numpy()

plt.figure(figsize=(6, 4))
plt.scatter(data[:, 0], data[:, 1], alpha=0.4, label="Real")
plt.scatter(generated[:, 0], generated[:, 1], alpha=0.6, label="Generated")
plt.title("2D Bimodal Gaussian GAN")
plt.legend()
plt.show()
```
(c) Observe the results

Train for a modest number of epochs and examine:

- how generated samples change over time
- whether they match the real distribution

Include one figure showing real data points and generated points. And write 3 short bullet points or sentences describing what you observed.
![[Pasted image 20261115213656.png]]
- The generator formed a bent, two-segment piecewise linear trajectory with a sharp vertex near $(1.7, 1.6)$ instead of a closed circle.
- Generated points roughly follow the perimeter of the real points in the upper-right arc of the ring from roughly $(0, 2.0)$ down to $(1.9, -0.3)$, leaving the entire left and bottom sections of the circle uncovered.
- While the generator avoided placing points inside the hollow center, the upper segment overshoots far outside the real distribution out to $(-4.7, 3.0)$.

(d) Reflection

Did the GAN learn the distribution well, or did it show instability or mode collapse? Explain using your plot.

The GAN showed collapse and training instability. Because a small ReLU MLP partitions the latent space into piecewise linear regions, the generator folded the 2D Gaussian noise along a single hinge to hug the top-right arc of the ring. However, without enough capacity or training stability to wrap completely around the circular plot, the remaining mass collapsed onto an unbounded tangent ray extending out to $(-4.7, 3.0)$.