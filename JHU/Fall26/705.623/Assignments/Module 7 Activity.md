#### **1. Data Geometry (Lecture 7A)**

You are given a dataset of 10 points in 2D space:

| x   | y   |
| --- | --- |
| 2.5 | 2.4 |
| 0.5 | 0.7 |
| 2.2 | 2.9 |
| 1.9 | 2.2 |
| 3.1 | 3.0 |
| 2.3 | 2.7 |
| 2.0 | 1.6 |
| 1.0 | 1.1 |
| 1.5 | 1.6 |
| 1.1 | 0.9 |

Treat each row is a vector in R2.

Your goal is to describe the shape of this dataset by computing and interpreting the eigenvalues and eigenvectors of its covariance matrix.

(a) Center the Data by subtracting the mean of each column (x and y) from every point.
- $\mu_x = 1.81$, $\mu_y = 1.91$

| x     | y     |
| ----- | ----- |
| 0,69  | 0.49  |
| -1.31 | -1.21 |
| 0.39  | 0.99  |
| 0.09  | 0.29  |
| 1.29  | 1.09  |
| 0.49  | 0.79  |
| 0.19  | -0.31 |
| -0.81 | -0.81 |
| -0.31 | -0.31 |
| -0.71 | -1.01 |

(b) Calculate the 2 × 2 covariance matrix using the centered data.
- Unbiased estimator with $n=10$:  $\Sigma = \frac{1}{n-1} X^T X$
$$\Sigma = \frac{1}{9} \begin{bmatrix} 5.549 & 5.539 \\ 5.539 & 6.449 \end{bmatrix} \approx \begin{bmatrix} 0.61656 & 0.61544 \\ 0.61544 & 0.71656 \end{bmatrix}$$
(c) Compute the eigenvalues and eigenvectors of the covariance matrix.
- $\lambda_1 \approx 1.28403$, $\lambda_2 \approx 0.04908$
- $v_1 \approx \begin{bmatrix} 0.67787 \\ 0.73518 \end{bmatrix}, \quad v_2 \approx \begin{bmatrix} -0.73518 \\ 0.67787 \end{bmatrix}$
(d) Visualize the geometry:

- Create a scatter plot of the centered dataset.
- Draw the eigenvectors as arrows from the origin, scaled by the square root of their eigenvalues.

You may use Python/_matplotlib,_ but interpretation is required.

![[Figure_1_d.png]]
Answer briefly:
The scatter plot roughly forms an elliptical shape following the $y=x$ diagonal. The scaled vector with the first eigenvalue is aligned with the major axis of the ellipse while the other scaled vector with the second eigenvalue is aligned orthogonally.

(e) What does each eigenvector represent geometrically?
- They represent the orthogonal principal axes of the dataset's covariance ellipsoid.
(f) How do the eigenvalues relate to “spread” (variance) in each direction?
- Each eigenvalue equals the sample variance of the data projected onto the corresponding unit eigenvector. The square root of the eigenvalue gives the standard deviation along that principal axis. Thus directly giving us the spread in each direction. 
(g) If you compress the data to 1D, which eigenvector would you project onto and why?
- I would project onto the first eigenvector, $v_1$ since $\lambda_1 \gt \lambda_2$. This maximizes the projected variance which also minimizes the orthogonal projection error associated with $\lambda_2$
---

#### **2. SVD and Compression (Lecture 7B)**

Use the same centered dataset from Activity #1. 

Let X∈R10×2 be the centered data matrix, where each row is one centered point.

(a) Compute the SVD: X=U∑VT.

Answer:

- What are the singular values σ1,σ2?
	- $\sigma_1 \approx 3.40092$, $\sigma_2 \approx 0.66464$
- What are the right singular vectors (the columns of V)​?
	- $v_1 \approx \begin{bmatrix} 0.67787 \\ 0.73518 \end{bmatrix}, \quad v_2 \approx \begin{bmatrix} -0.73518 \\ 0.67787 \end{bmatrix}$
- How do the right singular vectors compare to the eigenvectors you computed in Activity #1?
	- The right singular vectors of $X$ are identical (up to a sign flip, $\pm 1$) to the eigenvectors of the covariance matrix $\Sigma$

You may compute SVD using a numerical tool such as NumPy. No hand-derivation is expected.

(b) Construct the rank-1 approximation: X1=σ1u1v1T.

This keeps only the largest singular value (the strongest direction).

Then:

- Plot the original centered data.
- Plot the reconstructed rank-1 points (rows of X1​).
- Draw the dominant direction v1.
![[Figure_2_b.png]]
(c) Compute σ12, σ22.
- $\sigma_1^2 \approx 11.5663$, $\sigma_2^2 \approx 0.4417$
Then answer: 

- What fraction of the total variation is captured by keeping only σ1?
	- $\frac{\sigma_1^2}{\sigma_1^2 + \sigma_2^2} = \frac{11.5663}{12.0080} \approx 0.9632$
- What does the smaller singular value represent geometrically?
	- $\sigma_2$ represents the residual orthogonal spread of the datapoints from the 1D subspace spanned by $v_1$.

Answer briefly:

(d) Why does keeping only the largest singular value "compress" the dataset?
- This compresses the dataset since we're storing only the vector $\sigma_1 u_1$ and the d-dimensional vector $v_1$ instead of the original $n \times d$ coordinates. This compresses 20 values into 12.
(e) What kind of structure is preserved in a rank-1 approximation?
- It preserves the relative ordering and spacing of points along the axis of maximum covariance.
(f) If this dataset contained noise, how might low-rank approximation help?
- Low rank approximation could help remove the orthogonal subspace where the signal-to-noise ratio is low, effectively flattening out the values along the axis of maximum covariance.

---

#### **3. PCA as a Data Processing Pipeline (Lecture 7C)**

In Activities 7A and 7B, you explored how eigenvectors and SVD identify important directions in a dataset. In Lecture 7C, we extend these ideas to Principal Component Analysis (PCA) as part of a data processing pipeline.

In machine learning, a **pipeline** is a sequence of steps used to prepare and transform data before using it to build models. A common practice is to divide a dataset into two parts:

- **Training data:** Used to learn patterns and determine model parameters.
    
- **Testing data:** Kept separate to evaluate how well a model performs on data it has not seen before.
    

When PCA is part of a machine learning pipeline, we calculate the mean and principal components using only the training data. We then apply the same transformation to the testing data. This helps prevent **data leakage**, where information from the testing data unintentionally influences the model development process.

In this activity, we will focus on the PCA transformation step. You do not need to train or evaluate a machine learning model.

We will also begin using [**PyTorch**Links to an external site.](https://docs.pytorch.org/tutorials/beginner/basics/tensorqs_tutorial.html), a Python library for numerical computing and machine learning. No previous PyTorch experience is required. The starter code is provided; your task is to run it, make small modifications, and interpret the results.

We will use the same 10-point dataset from Activities 7A and 7B.

```python
import torch

# Original dataset: 10 samples, 2 features
X = torch.tensor([
    [2.5, 2.4],
    [0.5, 0.7],
    [2.2, 2.9],
    [1.9, 2.2],
    [3.1, 3.0],
    [2.3, 2.7],
    [2.0, 1.6],
    [1.0, 1.1],
    [1.5, 1.6],
    [1.1, 0.9]
], dtype=torch.float64)

# Step 1: Split into training and testing data
X_train = X[:8]
X_test = X[8:]

# Step 2: Compute the mean using training data only
mean = X_train.mean(dim=0)

# Step 3: Center both datasets using the training mean
train_centered = X_train - mean
test_centered = X_test - mean

# Step 4: Compute SVD using training data only
U, S, Vh = torch.linalg.svd(
    train_centered, full_matrices=False
)

# Step 5: Select the number of components
k = 1
V_k = Vh[:k, :].T

# Step 6: Project data onto the selected components
train_reduced = train_centered @ V_k
test_reduced = test_centered @ V_k

print("Original training shape:", X_train.shape)
print("Reduced training shape:", train_reduced.shape)

print("Original testing shape:", X_test.shape)
print("Reduced testing shape:", test_reduced.shape)

# Step 7: Calculate explained variance ratio
explained_ratio = S**2 / torch.sum(S**2)

print("Explained variance ratios:", explained_ratio)
print("Variance retained:", explained_ratio[:k].sum().item())
```

(a) Run the code with `k = 1`. Record the dimensions of the original and transformed training and testing datasets. What does each dimension represent?
```
Original training shape: torch.Size([8, 2])
Reduced training shape: torch.Size([8, 1])
Original testing shape: torch.Size([2, 2])
Reduced testing shape: torch.Size([2, 1])
Explained variance ratios: tensor([0.9590, 0.0410], dtype=torch.float64)
Variance retained: 0.9590317349908305
```
- The training shapes indicate 8 training samples, 2 original features, 8 training samples and 1 principal component score (as defined with k).
- The testing shapes indicate 2 test samples, 2 original features, 2 test samples and 1 principal component score (as defined with k).

(b) Change `k` to 2 and run the code again. How do the dimensions and retained explained variance change?
```
Original training shape: torch.Size([8, 2])
Reduced training shape: torch.Size([8, 2])
Original testing shape: torch.Size([2, 2])
Reduced testing shape: torch.Size([2, 2])
Explained variance ratios: tensor([0.9590, 0.0410], dtype=torch.float64)
Variance retained: 1.0
```
- The reduced shapes become \[8, 2\] and \[2, 2\]. This because a pure orthogonal basis rotation of the data with zero information loss. Thus a full 100% retained variance.

(c) Why do we calculate the mean and principal components using only the training data rather than the entire dataset?  
- Only the training data is used to prevent data leakage, where having the test data end up in the training data ends up introducing influence into the training phase. This makes it so that the engineered parameters are subject to unwanted influence, violating test data principles.

(d) Why must the testing data be transformed using the same mean and principal components obtained from the training data?
- We need to use the same mean and principal since the downstream model learns weights that are associated to the specific coordinate system defined by the training set. Different mean and principal components would completely transform the vector space, invalidating the learned parameters.

(e) Suppose you are working with a dataset containing hundreds of features. How might you decide how many principal components to retain? Explain briefly.
- We can choose the number of principal components to retain by calculating the cumulative explained variance threshold, where we choose the smallest $k$ such that $\frac{\sum_{i=1}^k \sigma_i^2}{\sum_{j=1}^d \sigma_j^2} \ge \tau$, where $\tau \in [0.90, 0.99]$.

(f) PCA identifies directions that capture the greatest variance. Does retaining the most variance necessarily preserve the most useful information for predicting an outcome? Explain briefly.
-  No, PCA is an unsupervised technique that maximizes the marginal variance of the set of chosen features $X$ without regard to the target label $y$. The target label $y$ could be completely within the low-variance subspaces that PCA discards.

---

#### **4. Least Squares and Numerical Conditioning (Lecture 7D)**

In Lecture 7D, we learned how least squares finds the best-fitting model parameters by minimizing the squared residuals. We also discussed why numerical conditioning matters: small changes in the data can sometimes produce large changes in the estimated parameters.

In this activity, you will use PyTorch to compare two least-squares problems and investigate how nearly dependent features affect numerical stability.

```python
import torch

x = torch.tensor([1., 2., 3., 4., 5.],
                 dtype=torch.float64)
y = torch.tensor([2., 3., 5., 4., 6.],
                 dtype=torch.float64)

# Model 1: One input feature
X1 = torch.stack([torch.ones_like(x), x], dim=1)

# Model 2: Two nearly dependent features
x2 = x + torch.tensor(
    [0., 0.001, -0.001, 0.001, -0.001],
    dtype=torch.float64
)
X2 = torch.stack([torch.ones_like(x), x, x2], dim=1)

# Solve least squares
beta1 = torch.linalg.lstsq(X1, y).solution
beta2 = torch.linalg.lstsq(X2, y).solution

# Compute residual norms and condition numbers
for name, X, beta in [
    ("Model 1", X1, beta1),
    ("Model 2", X2, beta2)
]:
    print(name)
    print("Parameters:", beta)
    print("Residual norm:",
          torch.linalg.norm(y - X @ beta).item())
    print("Condition number:",
          torch.linalg.cond(X).item())
```

(a) Run the code. Compare the condition numbers of `X1` and `X2`. Which model is more ill-conditioned, and why?
```
Model 1
Parameters: tensor([1.3000, 0.9000], dtype=torch.float64)
Residual norm: 1.378404875209022
Condition number: 8.36574631273694
Model 2
Parameters: tensor([   1.6667,  611.8889, -611.1111], dtype=torch.float64)
Residual norm: 0.7453559925000486
Condition number: 7961.613284297469
```
- `X1` $\approx$ 8.36574, `X2` $\approx$ 7961.61328. `X2` is significantly more ill-conditioned than `X1` since the nearly dependent features makes `X2` almost rank-deficient. This makes its smallest singular value  $\sigma_{min}$ close to zero, which inflates the condition number, $\frac{\sigma_{max}}{\sigma_{min}}$.

(b) Compare the estimated parameters and residual norms. Does a smaller residual necessarily indicate more reliable parameter estimates?
- No, a smaller residual does not necessarily indicate more reliable parameter estimates. `X2` has nearly half the residual norm of `X1` due to the added agree of freedom for the 0.001 pattern. The solver needed to add massive opposing weights of 611.8889 and -611.1111 to compensate, yielding highly unstable predictions compared to 0.9000.

(c) Increase the first value of `y` by 0.01 and rerun the least-squares calculations. Compare how the parameters change in the two models. What does this tell you about numerical sensitivity?
```
Model 1
Parameters: tensor([1.3080, 0.8980], dtype=torch.float64)
Residual norm: 1.3769676829904178
Condition number: 8.36574631273694
Model 2
Parameters: tensor([   1.6753,  612.9978, -612.2222], dtype=torch.float64)
Residual norm: 0.7393931445600153
Condition number: 7961.613284297469
```
- Larger slope parameters are far more sensitive to miniscule value changes than smaller slope parameters. Model 1's parameters only changed by 0.002 while Model 2 about 1.1111, a significant change when compared to each other. This probably infers that the condition number acts as an amplification factor for the slope parameters.

(d) Briefly explain why nearly dependent features can make least-squares solutions unstable.
- From a geometric perspective, when the columns are well separated, the problem space has a clear geometric shape. This allows least-squares to properly calculate how much weight belongs to each value/vertex of the shape. However, nearly dependent features create a thin and flat shape which can result in many different coefficient vectors producing nearly the same predictions. Thus small changes to the dataset can yield drastically different coefficients.