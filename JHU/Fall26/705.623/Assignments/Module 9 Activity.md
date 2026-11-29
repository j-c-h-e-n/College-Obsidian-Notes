#### **1. Thinking in Terms of Agent and Environment (Lecture 9A)**

Choose one example of an AI system that must make decisions over time, such as a robot, a game-playing system, a navigation tool, or a recommendation system.

Write a short response in which you describe the problem using the basic agent–environment framework from this lecture. Identify the **agent**, the **environment**, the **possible actions**, the **states or information the agent should pay attention to**, and the **rewards or goals** that would guide behavior. Then explain why this is a **sequential decision-making** problem rather than a one-step prediction problem, and briefly discuss how a policy would help the agent decide what to do over time. If relevant, comment on why future rewards might matter more or less than immediate rewards.

This activity is meant to help you translate a real-world AI task into the early language of states, actions, rewards, and policies that will support the formal MDP framework in the next lecture.

One use of an AI system that makes decisions over time is an individual rating system in a competitive team based first person shooter. The agent in this case would be the rank adjustment engine (MMR/RR controller) that operates within an environment defined by the active player base, latent skill distributions, and stochastic in-game performance variability. The observed state consists of the player's current rating and uncertainty estimates ($\mu, \sigma^2$), recent volatility history, and match-specific context: ally versus enemy average MMR differentials, round margins, and individual performance metrics (such as combat score or encounter win rates adjusted for opponent skill). The action space is the scalar rating update ($\Delta \text{MMR}$) and variance adjustment applied to the player's profile post-match. The reward measures rating system fidelity: maximizing the predictive accuracy of future match outcomes (e.g., minimizing log-loss), accelerating convergence for displaced accounts (such as "smurfs" or returning veterans), and penalizing artificial rating inflation and churn-inducing rating volatility.

This is fundamentally a sequential decision-making problem because each rating adjustment shifts the player's placement in future matchmaking queues, directly altering subsequent opponent difficulty, game balance, and future performance distributions. A closed-loop policy dictates the dynamic step size (analogous to a Kalman gain), determining when anomalous performance warrants an aggressive MMR leap versus when it should be attributed to statistical noise. Crucially, future rewards matter more than immediate rewards: a myopic agent might heavily reward a single high-kill game to immediately reflect raw output, but this creates severe rating whiplash and degrades match quality downstream. An optimal long-term policy accepts minor short-term update delays to preserve rating stability, monotonic convergence, and persistent predictive validity across dozens of future matches.

---

#### **2. Modeling an MDP (Lecture 9B)**

Revisit the same sequential decision problem you used in Activity #1, or choose another simple real-world example, such as managing inventory in a small store or deciding how a delivery drone should move under uncertain weather conditions. In Module 9A, you identified the problem from an agent–environment perspective. In this activity, take that same example one step further by expressing it more formally as a **Markov Decision Process (MDP)**. Define the problem in terms of its **states**, **actions**, **transition behavior**, and **reward structure**. Then explain whether your state definition appears to satisfy the **Markov property**, and describe what the **state value** and **action value** would mean in your example. Conclude with 4–6 sentences explaining how the **Bellman equation** represents long-term decision quality in this setting and how this formal MDP view goes beyond the more intuitive description from Module 9A.

The competitive rating adjustment system is formalized as a stationary Markov Decision Process defined by the tuple $\langle \mathcal{S}, \mathcal{A}, \mathcal{P}, \mathcal{R}, \gamma \rangle$:
- State Space $\mathcal{S}$: A continuous belief and match-context vector $s = (\mu, \sigma^2, \Delta_{\text{lobby}}, \mathbf{x}_{\text{perf}})$, where $\mu \in \mathbb{R}$ is the player's current latent skill mean, $\sigma^2 \in \mathbb{R}^+$ represents epistemic uncertainty (rating variance), $\Delta_{\text{lobby}} = \bar{\mu}_{\text{opponents}} - \bar{\mu}_{\text{allies}}$ denotes the net rating disparity between teams, and $\mathbf{x}_{\text{perf}} \in \mathbb{R}^d$ contains match telemetry (round differential, encounter win rates conditioned on opponent rank, and combat score).
    
- Action Space $\mathcal{A}$: The post-match adjustment tuple $a = (\Delta \mu, \Delta \sigma^2)$, where $\Delta \mu \in [-\Delta_{\max}, \Delta_{\max}]$ represents the signed scalar rating update (MMR gain/loss) and $\Delta \sigma^2 \le 0$ represents the variance reduction factor reflecting gained confidence.
    
- Transition Probabilities $\mathcal{P}(s' \mid s, a)$: The internal belief update is deterministic: $\mu_{t+1} = \mu_t + \Delta \mu$ and $\sigma_{t+1}^2 = \sigma_t^2 + \Delta \sigma^2$. The external transition is stochastic: the matchmaking queue uses $\mu_{t+1}$ to place the player into a new lobby, generating a downstream match context $\Delta_{\text{lobby}}'$ and realization of performance telemetry $\mathbf{x}_{\text{perf}}' \sim P(\mathbf{x} \mid \mu_{t+1}, \sigma_{t+1}^2)$. The transition distribution $P(s' \mid s, a)$ is thus the conditional density of entering match context $(\Delta_{\text{lobby}}', \mathbf{x}_{\text{perf}}')$ given updated rating parameters $(\mu_{t+1}, \sigma_{t+1}^2)$.
    
- Reward Function $\mathcal{R}(s, a, s')$: A multi-objective evaluation of rating quality:
    
    $$R(s, a, s') = -\mathcal{L}_{\text{Brier}}\big(y', \hat{P}(\text{Win} \mid \mu', \Delta_{\text{lobby}}')\big) - \lambda_1 (\Delta \mu)^2 - \lambda_2 \mathbb{I}(\text{churn})$$
     
    The reward penalizes prediction error (Brier score or cross-entropy loss) on the subsequent match $y' \in \{0, 1\}$, penalizes high rating volatility $(\Delta \mu)^2$ to avoid jarring rating whiplash, and applies a heavy penalty if the player churns out of the game queue.
    
- Discount Factor $\gamma$: $\gamma \in [0, 1)$, parameterizing the relative weight of asymptotic rating stability and lifelong engagement versus immediate single-match calibration.

The state formulation satisfies the Markov property:

$$P(s_{t+1} \mid s_t, a_t, s_{t-1}, a_{t-1}, \dots, s_0, a_0) = P(s_{t+1} \mid s_t, a_t)$$

Because $(\mu_t, \sigma_t^2)$ operates as a Bayesian sufficient statistic for the player's entire historical performance distribution, historical matches impart no conditional mutual information about future performance once $(\mu_t, \sigma_t^2)$ and current game telemetry $\mathbf{x}_{\text{perf}, t}$ are known. Future matchmaking difficulty and performance distributions depend strictly on the current updated rating state and action.
- State-Value Function $V^\pi(s)$: The expected cumulative discounted reward achieved over the player's remaining career matches starting from current rating and performance state $s$, under rating adjustment policy $\pi$:
$$V^\pi(s) = \mathbb{E}_\pi \left[ \sum_{k=0}^\infty \gamma^k R(s_{t+k}, a_{t+k}, s_{t+k+1}) \;\middle\vert{}\; s_t = s \right]$$
	It measures how accurately and stably the system can predict and balance all downstream matches for a player who currently occupies state $s$.
- Action-Value Function $Q^\pi(s, a)$: The expected cumulative discounted system reward of applying a specific rating update $a = (\Delta \mu, \Delta \sigma^2)$ to a player in state $s$, and subsequently following policy $\pi$ for all future matches.
    
The Bellman equation expresses long-term decision quality by decomposing the value of a rating adjustment into the immediate predictive fidelity of the subsequent match plus the expected, discounted stability of the player's entire downstream matchmaking trajectory:

$$V^*(s) = \max_{a \in \mathcal{A}} \left[ \mathbb{E}_{s'} \left[ R(s, a, s') + \gamma V^*(s') \right] \right]$$

Through this recursive relationship, the controller prevents myopic overreactions to single-game statistical outliers, recognizing that an overly aggressive rating swing degrades matchmaking balance and inflates prediction error across subsequent games. While the qualitative description in earlier merely identified the static components of the feedback loop, the formal MDP models rank adjustment as an optimal stochastic control problem over a continuous belief state. It instead uses hand-tuned rating increments with an objective function that balances convergence speed against uncertainty. Consequently, the Bellman framework allows the system to optimize dynamic update schedules that maximize lifelong predictive likelihood and player retention rather than relying on static, one-step heuristics.

---

#### **3. Value Iteration and Policy Extraction (Lecture 9C)**

In this activity, apply value iteration to a small Markov Decision Process and use the resulting values to determine the best action in each state.

Consider the following MDP:

- States: **S1, S2, S3, Goal**
- Actions available:
    - From S1:
        - a -> S2 with reward 2
        - b -> S3 with reward 1
    - From S2:
        - a -> Goal with reward 5
        - b -> S3 with reward 0
    - From S3:
        - a -> Goal with reward 3
        - b -> S2 with reward 1
- Goal is a terminal state with value 0.
- Discount factor: γ=0.9

Assume all state values are initialized to 0.

Perform **two iterations of value iteration** for states S1, S2, and S3. Then, based on your updated values after the second iteration, identify the best action in each non-terminal state. In a short paragraph, explain how this activity illustrates Bellman optimality and how value iteration supports model-based planning in MDPs.

Iteration 1 ($k = 1$):
Since $V_0(s') = 0$ for all states:
- **State $S_1$:**
    - $Q_1(S_1, a) = R(S_1, a) + \gamma V_0(S_2) = 2 + 0.9(0) = 2.0$
    - $Q_1(S_1, b) = R(S_1, b) + \gamma V_0(S_3) = 1 + 0.9(0) = 1.0$
    - $V_1(S_1) = \max(2.0, 1.0) = 2.0$
- **State $S_2$:**
    - $Q_1(S_2, a) = R(S_2, a) + \gamma V_0(\text{Goal}) = 5 + 0.9(0) = 5.0$
    - $Q_1(S_2, b) = R(S_2, b) + \gamma V_0(S_3) = 0 + 0.9(0) = 0.0$
    - $V_1(S_2) = \max(5.0, 0.0) = 5.0$
- **State $S_3$:**
    - $Q_1(S_3, a) = R(S_3, a) + \gamma V_0(\text{Goal}) = 3 + 0.9(0) = 3.0$
    - $Q_1(S_3, b) = R(S_3, b) + \gamma V_0(S_2) = 1 + 0.9(0) = 1.0$
    - $V_1(S_3) = \max(3.0, 1.0) = 3.0$

After Iteration 1:
$$V_1(S_1) = 2.0, \quad V_1(S_2) = 5.0, \quad V_1(S_3) = 3.0$$
Iteration 2 ($k = 2$)
Using $V_1(S_1) = 2.0$, $V_1(S_2) = 5.0$, $V_1(S_3) = 3.0$, $V_1(\text{Goal}) = 0$:
- **State $S_1$:**
    - $Q_2(S_1, a) = R(S_1, a) + \gamma V_1(S_2) = 2 + 0.9(5.0) = 2 + 4.5 = 6.5$
    - $Q_2(S_1, b) = R(S_1, b) + \gamma V_1(S_3) = 1 + 0.9(3.0) = 1 + 2.7 = 3.7$
    - $V_2(S_1) = \max(6.5, 3.7) = 6.5$
    - $\pi^*(S_1) = a$
- **State $S_2$:**
    - $Q_2(S_2, a) = R(S_2, a) + \gamma V_1(\text{Goal}) = 5 + 0.9(0) = 5.0$
    - $Q_2(S_2, b) = R(S_2, b) + \gamma V_1(S_3) = 0 + 0.9(3.0) = 0 + 2.7 = 2.7$
    - $V_2(S_2) = \max(5.0, 2.7) = 5.0$
    - $\pi^*(S_2) = a$
- **State $S_3$:**
    - $Q_2(S_3, a) = R(S_3, a) + \gamma V_1(\text{Goal}) = 3 + 0.9(0) = 3.0$
    - $Q_2(S_3, b) = R(S_3, b) + \gamma V_1(S_2) = 1 + 0.9(5.0) = 1 + 4.5 = 5.5$
    -  $V_2(S_3) = \max(3.0, 5.5) = 5.5$
    - $\pi^*(S_3) = b$

After Iteration 2:
$$V_2(S_1) = 6.5, \quad V_2(S_2) = 5.0, \quad V_2(S_3) = 5.5$$

The best action is $\pi(S_1) = a$, $\pi(S_2) = a$, and $\pi(S_3) = b$
This exercise demonstrates Bellman optimality through dynamic programming backups: local myopic decisions give way to optimal long-horizon plans as downstream value estimates propagate upstream. In Iteration 1, state $S_3$ greedily preferred action $a$ over $b$ ($3.0 > 1.0$) because only immediate rewards were visible. Once the downstream utility of $S_2$ ($V_1(S_2) = 5.0$) was incorporated in Iteration 2, action $b$ became dominant ($5.5 > 3.0$), establishing that routing through $S_2$ yields a higher cumulative return than exiting immediately to the Goal. Value iteration leverages known transition models $\mathcal{P}$ and reward functions $\mathcal{R}$ to iteratively apply the Bellman optimality operator, converging toward fixed-point optimal state values $V^*$ from which globally optimal policies are directly extracted.

---

#### **4. The Q-Table Quest (Lecture 9D)**

Consider a small environment with **2 states** and **2 actions** per state.

States: s0, s1

Actions: a0, a1

Deterministic transitions and rewards:

|   |   |   |
|---|---|---|
|From (s,a)|Next state s′|Reward γ|
|(s0,a0)|s0|1|
|(s0,a1)|s1|0|
|(s1,a0)|s0|4|
|(s1,a1)|s1|2|

Given:

- Discount factor: γ=0.9
- Learning rate: α=1.0
- Initial Q-values: All zeros

Q-learning update rule: Q(s,a)←Q(s,a)+α[r+γmaxa′Q(s′,a′)−Q(s,a)]

Agent path:

- (s0,a0)→s0
- (s0,a1)→s1
- (s1,a0)→s0
- (s1,a1)→s1

(a) Start with a **2×2 Q-table** filled with zeros.

(b) Apply the **Q-learning update** for each of the four transitions in order.

(c) After each update, record the new Q-table.

(d) At the end, report the **final Q-table**.

(e) After completing the updates, respond briefly to the following:

- Which state-action pair ended with the highest Q-value, and why?
	- $(s_1, a_1)$ ended with $6.41$, the highest since action $a_1$ loops back to state $s_1$, allowing the agent to harvest future returns. This update happens after ($s_1, a_0)$ so it uses a higher value of 4.1, which resulted in $2 + 0.9*4.9 = 6.41$.
- How does the update rule incorporate possible future reward?
	-  Future rewards are incorporated through the $\gamma \max_{a'}Q(s', a')$ component. This acts as a bootstrap estimate of the optimal expected return from the successor $s'$, which propagates values backwards one transition step at a time.
- Why is Q-learning considered model-free?
	- It's model-free because action values are directly updated from the environment.  It doesn't require explicit transition probability models nor an analytical reward function to compute expectations.