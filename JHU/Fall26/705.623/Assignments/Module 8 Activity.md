#### **1. Visualizing Model Fit and Optimization (Lecture 7D/8A)**

In Lecture 7D, you saw that least squares fits a model by choosing parameter values that minimize prediction error. In Lecture 8A, we extended that idea by viewing learning as an optimization problem and discussing convex and non-convex functions.

Use the dataset below:

| x   | y   |
| --- | --- |
| 1   | 2   |
| 2   | 3   |
| 3   | 5   |
| 4   | 4   |
| 5   | 6   

Consider the linear model y^=wx+b.

Evaluate the model for the following three parameter choices:
- w=0.5, b=1
- w=1, b=1
- w=1.2, b=0.5 

(a) For each parameter choice, compute:
- the predicted value y^ for each data point
- the squared error (y−y^)2 for each data point
- the total squared error
Line 1: $w = 0.5, b = 1.0$($\hat{y} = 0.5x + 1$)
- $x = 1$: $\hat{y} = 1.5$, squared error $= (2 - 1.5)^2 = 0.25$
- $x = 2$: $\hat{y} = 2.0$, squared error $= (3 - 2.0)^2 = 1.00$
- $x = 3$: $\hat{y} = 2.5$, squared error $= (5 - 2.5)^2 = 6.25$
- $x = 4$: $\hat{y} = 3.0$, squared error $= (4 - 3.0)^2 = 1.00$
- $x = 5$: $\hat{y} = 3.5$, squared error $= (6 - 3.5)^2 = 6.25$
- Total Squared Error: $0.25 + 1.00 + 6.25 + 1.00 + 6.25 = \mathbf{14.75}$
    
Line 2: $w = 1.0, b = 1.0$ ($\hat{y} = 1.0x + 1$)
- $x = 1$: $\hat{y} = 2.0$, squared error $= (2 - 2.0)^2 = 0.00$
- $x = 2$: $\hat{y} = 3.0$, squared error $= (3 - 3.0)^2 = 0.00$
- $x = 3$: $\hat{y} = 4.0$, squared error $= (5 - 4.0)^2 = 1.00$
- $x = 4$: $\hat{y} = 5.0$, squared error $= (4 - 5.0)^2 = 1.00$
- $x = 5$: $\hat{y} = 6.0$, squared error $= (6 - 6.0)^2 = 0.00$
- Total Squared Error: $0.00 + 0.00 + 1.00 + 1.00 + 0.00 = \mathbf{2.00}$

Line 3: $w = 1.2, b = 0.5$ ($\hat{y} = 1.2x + 0.5$)
- $x = 1$: $\hat{y} = 1.7$, squared error $= (2 - 1.7)^2 = 0.09$
- $x = 2$: $\hat{y} = 2.9$, squared error $= (3 - 2.9)^2 = 0.01$
- $x = 3$: $\hat{y} = 4.1$, squared error $= (5 - 4.1)^2 = 0.81$
- $x = 4$: $\hat{y} = 5.3$, squared error $= (4 - 5.3)^2 = 1.69$
- $x = 5$: $\hat{y} = 6.5$, squared error $= (6 - 6.5)^2 = 0.25$
- Total Squared Error: $0.09 + 0.01 + 0.81 + 1.69 + 0.25 = \mathbf{2.85}$

(b) Draw a simple sketch of the 5 data points on an x−y plane.
(c) On the same sketch, draw the three candidate lines corresponding to the three parameter choices.
![[Figure_Discussion8_1bc.png]]
(d) Based on your calculations and sketch,

- Identify which line gives the smallest total squared error.
	- Line 2 ($w = 1.0, b = 1.0$) with a lowest total squared error of $2.00$.
- Briefly explain why least squares can be viewed as an optimization problem.
	- Least squares defines a scalar objective function $J(w, b) = \sum_{i=1}^n (y_i - (wx_i + b))^2$ measuring discrepancy over the parameter space. Fitting the model is framed as searching for parameter values $(w^*, b^*) = \arg\min_{w, b} J(w, b)$, transforming empirical estimation into an unconstrained continuous optimization task.
- Briefly explain why this problem is easier to reason about when the total squared error function is convex, meaning the error surface has a bowl-shaped form with a clear minimum.
	- A convex total squared error function guarantees that the loss surface forms a paraboloid ("bowl shape") where the Hessian matrix is positive semi-definite. Consequently, every local minimum is guaranteed to be a global minimum, precluding saddle points or suboptimal local traps and ensuring monotonic convergence under appropriate gradient descent updates.

---

#### **2. Comparing Optimization Updates (Lecture 8B/8C)**
Consider the one-dimensional objective function f(w)=(w−3)2.
Its gradient is f′(w)=2(w−3).
Suppose the initial parameter value is w0​=0.

(a) Basic Gradient Descent
Using learning rate α=0.2, compute the first three updates of gradient descent: wt+1​=wt​−αf′(wt​). 
For each step, report:
- the current value of wt​
- the gradient f′(wt)
- the updated value wt+1

Update rule: $w_{t+1} = w_t - \alpha f'(w_t)$
- Iteration 0:
    - Current value: $w_0 = 0$
    - Gradient: $f'(w_0) = 2(0 - 3) = -6$
    - Updated value: $w_1 = 0 - 0.2(-6) = 1.2$
- Iteration 1:
    - Current value: $w_1 = 1.2$
    - Gradient: $f'(w_1) = 2(1.2 - 3) = -3.6$
    - Updated value: $w_2 = 1.2 - 0.2(-3.6) = 1.92$
- Iteration 2:
    - Current value: $w_2 = 1.92$
    - Gradient: $f'(w_2) = 2(1.92 - 3) = -2.16$
    - Updated value: $w_3 = 1.92 - 0.2(-2.16) = 2.352$

(b) Adaptive-Style Update
Now, consider the following simplified adaptive update rule: wt+1​=wt​−αgt2+ϵgt​,

where 
- gt=f′(wt)
- α=0.2
- ϵ=10−8
Again compute the first three updates starting from w0=0.

Update rule: $w_{t+1} = w_t - \alpha \frac{g_t}{\sqrt{g_t^2 + \epsilon}}$, where $g_t = f'(w_t)$.
Because $\epsilon \ll g_t^2$, $\frac{g_t}{\sqrt{g_t^2 + \epsilon}} \approx \operatorname{sign}(g_t)$.
- Iteration 0:
    - Current value: $w_0 = 0$
    - Gradient: $g_0 = f'(0) = -6$
    - Effective step: $-0.2 \cdot \frac{-6}{\sqrt{36 + 10^{-8}}} = +0.2$
    - Updated value: $w_1 = 0 + 0.2 = 0.2$
- Iteration 1:
    - Current value: $w_1 = 0.2$
    - Gradient: $g_1 = f'(0.2) = 2(0.2 - 3) = -5.6$
    - Effective step: $-0.2 \cdot \frac{-5.6}{\sqrt{31.36 + 10^{-8}}} = +0.2$
    - Updated value: $w_2 = 0.2 + 0.2 = 0.4$
- Iteration 2:
    - Current value: $w_2 = 0.4$
    - Gradient: $g_2 = f'(0.4) = 2(0.4 - 3) = -5.2$
    - Effective step: $-0.2 \cdot \frac{-5.2}{\sqrt{27.04 + 10^{-8}}} = +0.2$
    - Updated value: $w_3 = 0.4 + 0.2 = 0.6$

(c) Compare the behaviors
Briefly answer
- Between basic gradient descent and the adaptive-style update, which method changes w by a larger amount in this example?
	- Basic gradient descent changes $w$ by a much larger amount in this example ($\Delta w = 2.352$ total versus $0.6$ for the adaptive update).
- Which method is less sensitive to gradient magnitude?
	- The adaptive update is completely insensitive to gradient magnitude; normalizing $g_t$ by $\sqrt{g_t^2 + \epsilon}$ enforces a constant step magnitude of $\alpha$ regardless of whether the slope is steep or shallow.
- What does this suggest about why different optimizers may behave differently during training, when adjusting model parameters to reduce error?
	- Optimizers navigate loss surfaces differently depending on how they account for gradient scale. Standard gradient descent steps scale proportionally to the steepness of the surface, risking oscillations or divergent updates in steep regions while stalling in flat regions. Adaptive optimizers (such as RMSprop and Adam) rescale updates by running variances of the gradients, stabilizing step sizes across poorly conditioned dimensions and varying loss terrains.

---

#### **3. Reasoning About Learning Behavior (Lecture 8D)**

In this activity, reflect on how gradient-based optimization works in two different learning settings discussed in this lecture.

Consider the following two models:

**Model 1: Logistic Regression**
y^=σ(wTx+b) trained using binary cross-entropy loss, with optional L2 regularization.

**Model 2: A Small Neural Network**
h=ReLU(W1x+b1), y^=σ(W2h+b2) trained using gradient descent.

Answer the following:
(a) Which model leads to a convex optimization problem, and which leads to a non-convex one?
- Logistic regression with binary cross-entropy (and optional L2 regularization) is a convex optimization problem (strictly convex with L2 regularization). The multi-layer neural network is **non-convex** due to the composition of non-linear ReLU activations and parameter product interactions between layers.

(b) Why is optimization generally easier for logistic regression than for neural networks?
- Logistic regression possesses a unimodal loss landscape where every stationary point ($\nabla L = 0$) is an absolute global minimum. Neural networks induce complex, multimodal loss landscapes populated with non-global local minima, saddle points, flat plateau regions, and permutation symmetries.

(c) Why does the neural network require backpropagation?
- Hidden layers lack direct supervisory training targets. Backpropagation is the algorithmic application of the multivariable calculus chain rule, propagating error signals backward from the scalar loss output to intermediate representations to compute analytical partial derivatives ($\nabla_{W_1} L, \nabla_{b_1} L$) for hidden layer parameters.

(d) What role does regularization play in gradient-based learning?
- Regularization (e.g., L2 weight decay) introduces a parameter penalty $\frac{\lambda}{2}\Vert{}w\Vert{}_2^2$, modifying the gradient step to $w_{t+1} = (1 - \alpha \lambda)w_t - \alpha \nabla L_{\text{data}}$. This contracts parameter magnitudes, restricts effective hypothesis space capacity, conditions the curvature of the Hessian matrix, and reduces model variance to prevent overfitting.

(e) Suppose the learning rate is set too small or too large. How would training behavior change?
- Too small: Extremely slow convergence requiring excessive training epochs, high computational cost, and vulnerability to stalling indefinitely on flat plateaus or saddle points.
- Too large: Updates overshoot minima, causing the loss trajectory to oscillate erratically, diverge, or trigger numerical overflow (`NaN`/`inf`).

(f) In 3-4 sentences, explain this statement:  
**Learning is an optimization process, but the challenge of that optimization depends strongly on the model structure.**
- Machine learning casts empirical risk minimization as mathematical optimization over a parameterized functional space. However, model architecture directly dictates the geometry and curvature of the resulting loss landscape. Linear parameterizations retain convexity and guarantee global convergence, whereas multi-layer non-linear compositions introduce non-convex topologies characterized by saddle points and gradient pathology. Thus, architectural choices determine whether an optimizer navigates a well-conditioned basin or an irregular, ill-conditioned landscape.