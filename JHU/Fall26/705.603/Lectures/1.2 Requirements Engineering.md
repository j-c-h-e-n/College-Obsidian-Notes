## Basics of Requirements Engineering
What is Requirements Engineering?
>A systematic process in software engineering that focuses on identifying, documenting, and maintaining a set of agreed-upon requirements for a software system.

---
Importance of Requirements Engineering
- Alignment with Business Goals
- Improved User Satisfaction
- Organizational Buy-in
- Cost and Time Efficiency

Stakeholder: any individual, group, or organization that has an interest in or can be affected by the outcomes of a project, process, or decision.

---
Requirements Gathering Process
- Iterative and on-going.
- Continuously updated to reflect the system at every stage of development.
![[Pasted image 20260901211115.png]]
![[Pasted image 20260901211704.png]]

---
## Elicitation Phase
Goals of Elicitation
![[Pasted image 20260901211737.png]]

---
Key Techniques
![[Pasted image 20260901211830.png]]
![[Pasted image 20260901211930.png]]
![[Pasted image 20260901212044.png]]

---
Common Challenges
![[Pasted image 20260901212237.png]]

---
## Specification Phase
Goals of Specification
- User Requirements: High-level statements of what the user needs or expects from a system:
	- Abstract and broad.
	- User-centric
	- Non-technical language.
- System Requirements: Low-level descriptions that the system must provide in order to meet the user requirements:
	- Detailed and specific.
	- Implementation-centric.
	- Technical language.
![[Pasted image 20260901212459.png]]

---
Types of Requirements
- Functional: describe what the system **should** do.
	- Focuses on user requirements and specific operations.
	- Tested directly through specific actions or scenarios within the system.
	- Detailed in use cases.
- Non-Functional: define **how** the system performs certain functions.
	- Focus on system qualities of system performance.
	- Tested through performance measures and metrics.
	- Described in system architecture diagrams, and performance standards.

---
## Validation Phase
Goals of Validation
![[Pasted image 20260901212900.png]]

---
Key Techniques
![[Pasted image 20260901212911.png]]

---
## Model Requirements
Requirements for ML Systems
1. Reliability
	- A predictive model should provide consistent accurate predictions within an acceptable range.
2. Scalability
	- The system should provide consistent results even as the number of users increase.
3. Maintainability
	- Ease of modifications and upgradability with minimal downtime.
4. Adaptability
	- The ability to shift and adopt different plans.
![[Pasted image 20260901213255.png]]
![[Pasted image 20260901213408.png]]

---
Specifying the ML Task
- Operational Objectives: high-level goals that an organization aims to achieve.
- Model Objectives: Specific targets related to the performance of ML models used within a business application. Technical.

1. Defining the Model Objective
	- Aligned with and support business objectives.
	- Measured in terms of statistical metrics, as opposed to operational metrics.
	- Impactful contributions to business objectives.
2. Specifying Inputs and Outputs (the Task)
	- Define a problem domain.
		- Define the operational objective.
		- Define the model objective.
	- ex: ![[Pasted image 20260901213859.png]]
3. Selecting the Proper Model Category
	- Supervised learning - data is predefined (labeled).
		- ![[Pasted image 20260901214008.png]]
	- Unsupervised learning
		- ![[Pasted image 20260901214052.png]]

---
