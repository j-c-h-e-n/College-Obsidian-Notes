#### **1.** **Autonomous Vehicle as an AI System (Lecture 1A)**

An autonomous vehicle is a complex AI system composed of multiple interacting components.

Consider how an autonomous vehicle implements the complete perception-reasoning-action-feedback loop in real-time, orchestrating multiple algorithmic systems to navigate safely through complex environments. List the key components involved at each stage of the system (perception, reasoning, action, and feedback).

Perception:
- There are multiple components, hardware and software wise that are involved in perception. An autonomous vehicle requires extensive total lidar coverage through lidar sensors, they may include live recording video camera hardware (similar to Tesla's post-lidar hardware solution), and other radar-related systems. Paired with hardware will be software in the form of Convolutional Neural Networks or signal processing algorithms that can interpret the information being fed into the system.
Reasoning:
- This requires sophisticated hardware relating to compute power, such as NVIDIA's DRIVE systems that offer hardware and software solutions. Machine Learning and Inference models would likely play a role in the evaluation of real-time analysis and response to determine the best approach and split second decision making for real world events.
Action:
- Inputs such as throttle, brake, steering wheel, and general road communication through lights are all actions the autonomous vehicle uses to translate their reasoning into reality.
Feedback:
- Real world results gathered from sensor inputs compared to internally simulated data. The data gathered from collision avoidance and object detection systems immediately after action is taken. As well as human intervention through manual input can be all considered as components in providing the autonomous driving system feedback.
---

#### **2. Algorithm Comparison: Fibonacci Computation (Lecture 1B)**

Computing Fibonacci numbers reveals the dramatic impact of algorithmic choices.

Given two algorithms below that both are to compute Fibonacci numbers.

- For each algorithm, analyze and explain its time and space complexity.
- For _n_ = 40, compare how the two algorithms would differ in practice (e.g., number of operations/calls, runtime behavior, and memory use).
  
**Pseudocode A: Naive Recursion**
```
function fib(n):
	if n <= 1:
		return n
	return fib(n-1) + fib(n-2)
``` 

**Pseudocode B: Dynamic Programming**
```
function fibDP(n):
	if n <= 1: 
		return n
	F[0] = 0
	F[1] = 1
	for i = 2 to n:
		F[i] = F[i-1] + F[i-2]
	return F[n]

```
- Pseudocode A has time complexity $O(2^n)$ as this Fibonacci function branches into two paths at every single return statement. But this is a gross upper bound estimate. The real complexity requires more calculation as the recursion tree is not perfectly balanced. However, it has a space complexity of $O(n)$, where the left recursive call will be exhausted, from `n` down to `1`.
- Pseudocode B is $O(n)$. The initial check and assignments of `F[0]` and `F[1]` do not impact runtime in any considerable way, but the loop from `i=2` to `n` is of `O(n)`. The loop inside is simply performing addition. The space complexity of this function is seemingly also $O(n)$ as the array space for the elements of `F[]` is being created and occupied at the same time, within the loop. But however, this can be optimized to $O(1)$ by only keeping track of the `F[i-1]` and `F[i-2]` elements as addition is performed.
- For $n=40$, code A contains `fib(n+1) - 1` addition operations for `n`, so `fib(41) - 1` operations in total. Code B contains exactly `n-1` addition operations as the first two, `0`, and `1` are created without addition. Code B will result in a more reliable runtime. If the system encounters an interruption but the result was able to be retrieved, Code B will return a complete Fibonacci calculation up to the point of the interruption. Code A would still have a fragmented tree of values. Code B also offers a much faster compute, as well as the same space complexity.
---

#### **3. Priority Queue as a Basic Data Structure (Lecture 1C)**

A priority queue stores items with assigned priorities. When an item is removed, the priority queue removes the item with the most important priority first, not necessarily the item that was added first.

Suppose we have a priority queue for processing tasks.

Lower numbers mean higher priority.

|          |              |
| -------- | ------------ |
| **Task** | **Priority** |
| A        | 4            |
| B        | 1            |
| C        | 3            |
| D        | 2            |

The tasks are inserted in this order: A, B, C, D.

Answer the following questions:

(a) Which task will be removed first?
- Task B as it has the highest priority and that "the priority queue removes the item with the most important priority first.... lower numbers mean higher priority."
(b) Which task will be removed second?
- Task D will be removed second.
(c) Is this the same order as a regular FIFO queue? Why or why not?
- This is not the same as a FIFO queue. A "First-In-First-Out" queue in the order of A, B, C, D will see task A being removed first as it was the first in the queue. Then B will be removed as it was second in the queue.
(d) If a new task **E** with priority **0** is added, which task should be removed next?
- If E was added with priority 0, given that B and D were already removed, then E should be removed next as it has the lowest priority out of 3 and 4.
(e) In one or two sentences, explain what makes a priority queue different from a regular queue.
- A priority queue relies on a pre-defined ordering that is not based on the order of queue insertion. 

---

#### **4. Algorithm Design Trade-offs (Lecture 1D)**

A company is designing an AI system that must classify incoming customer support messages as quickly and accurately as possible. The system will eventually process thousands of messages per hour, so it must work well in production, not just during testing.

In one to two short paragraphs, answer: What trade-offs should the team consider when designing this algorithm?

In your response, discuss at least **two** of the following trade-offs:

- **Time vs. accuracy:** Should the system use a deeper or more complex model if it improves accuracy but takes longer to run?
- **Space vs. speed:** Should the system be compressed to save memory, even if that may affect latency or accuracy?
- **Interpretability vs. complexity:** Should the team prefer a simpler model that is easier to explain, or a more complex model that may perform better?
- **Latency vs. throughput:** Should the system prioritize fast responses for each individual message or the ability to process many messages in batches?

Then briefly explain which trade-off you think is most important for this system and why.

The team should most consider time and accuracy as well as space and speed. Models and data require significant compute and resources and it gets extremely expensive when these systems are scaled up at large, while also trying to maintain operational usability. Hardware requirements such as dedicated compute units and short term context storage drive up the cost of adopting an effective AI system for customer support. 

However in my opinion, the most important trade-off is time and accuracy. The main problem with AI is the difficulty in generating proper, actionable responses. They can easily provide blatantly wrong answers if the team doesn't properly train their internal customer support model, especially if the models aren't properly reinforced with the tools and resources the company provides to customers. The more efficient and fast a model is, the more likely it has not spent the time deliberating and generating an accurate response. But if a model spends too much time trying to formulate the "best" response, the customers will not have a good experience, and company compute power is burned for an unnecessary purpose.