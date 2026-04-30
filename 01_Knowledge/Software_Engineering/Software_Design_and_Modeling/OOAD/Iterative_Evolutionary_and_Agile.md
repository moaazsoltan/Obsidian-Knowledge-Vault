---
tags:
aliases: 961a086c-bfa8-470b-8cde-46f540988703
created: 2025-10-04 19:41:20
modified: 2026-02-09 14:21:14
visit-later: true
parent:
---

# Iterative, Evolutionary and Agile
- Iterative and evolutionary development involves early programming and testing of partial systems in repeated cycles (iterations).
- Iterative, development happens in iterations. Evolutionary means the system faces change to better match requirements during every iteration. -
- Development starts as early as possible before requirements are defined in details
- Feedback and adaptation to clarify requirements and design
- Rely on short quick developments steps

## Waterfall

> [!danger] Waterfall
> Unlike waterfall development that attempts to determine all requirements and and specification at the beginning then does all the programming in a single long stride only to be disappointed that the final result barely solves the problem domain. Overall bad not worth analysing further except only knowing its pattern to specifically avoid superimposing it unto UP. Waterfall promotes big up-front speculative requimrents and design steps before programming.

## Agile
> All agile development is  iterative but all iterative development is agile

## Scrum
Scrum is a more structured version of agile that embraces cultural and organisation values. 

## How change is handled on an Iterative Project
> [!info]
> Software development is a domain of high change and instability also known as the domain of new product development. Change is the constant on software projects. In complex, changing systems feedback and adaptation are key for success.
> - Feedback from early development to refine requirements
> - Feedback from tests to refine design and models
> - Feedback from the progress of the team to tackle early features to refine schedule and estimates
> - Feedback from client and marketplace to re-priortise features

An essential driver of the Iterative approach is that it embraces change rather than fights it. Every Iteration involves choosing a small subsect of requirements and quickly designing implementing and testing it. This allows for rapid feedback (users, developers and tests) which shapes the subsequent iteration which beats any form of high-time investment speculation. This makes it easier to prove risky and critical design decisions early.
Work proceed through a series of structured build-feedback-adapt cycle that allows the system to converge towards its true path. 
![[Obsidian_Management/attachments/Pasted image 20251005015042.png]]
## Benefits of Iterative Development
* Less project failures
* Lower defect rates
* Early rather than late mitigation of high risks
* Early visible progress and feedback which means a refined system
* Learning within each iteration improves the development process as well.

## Iteration Timeboxing
Every iteration should between two to six week. Any longer and its subverting the principles of Iterative developments and almost super imposes waterfall cycles. Longer iterations might make complexity overwhelming as well and delays feedback.


> [!DANGER] Date slippage
> Date slippage is illegal. If it seems difficult to meet the deadline then **descope**. Remove tasks or requirements and push them to future iterations

## Iterative and Evolutionary Analysis and Design Example
### Summarised example
Assuming 20 iterations on the project before delivery
- Day 1: High level requirements analysis (use cases and key non functional requirements)
- Pick 10% of the use cases based on these criteria 
	- architecturally significant
	- high business value
	- high risk
- 1.5 days of intensive detailed analysis of of the assigned cases
- Iteration planning meeting. A subset of the chosen use cases are decide to be designed, built and tested within a timebox. Not with the intention to build all 3 use cases in the first iteration. Key is to break them down
- Iteration-1
	- First two days modelling and design work, sketching UML at whiteboards in a common war room coached and guided by chief architect
	- Start programming, testing and integrating work continuously. use UMLs as inspiration not absolute specifications.
	- One week before deadline ask if iteration can can be met. If not time to de-scope and push things to next iteration.
	- Code freeze on Tuesday of last week. Code must be integrated and tested to create a baseline
	- Wednesday demo partial system to stakeholders. Receive Feedback.
- Second Requirements workshop at the end of iteration one (Last Wednesday / Thursday)
	- Review refine material from last workshop
	- Pick another 10% or 15% of use cases using the same criteria and analyse them. 
	- When this is done perhaps 25% of use cases and non functional requirements will be written in details.
- Friday another iteration planning meeting
- Do iteation-2 just as we did iteration one
- Repeat process for 4 iterations and 5 requirements workshops. 
- End of iteration for 80% to 90% of requirements have been written and only 10% of the system implemented
- perhaps only 20% into the duration of the overall project. This is the end of the **Elaboration Phase.**
- Now we can estimate in detail the time and effort for the refined high quality requirements because of the significant realistic investigation, feedback and early programming and testing.
-  Unlikely further requirements workshops as requirements stabilised, though never fully frozen.
- Keep repeating iterations planning a meeting on each Friday to address the same 3 questions
	- Most Critical features
	- High Risk
	- High business impact
### Extended Example

![[Obsidian_Management/attachments/Pasted image 20251005105539.png|525]]
![[Obsidian_Management/attachments/Pasted image 20251005105559.png]]
![[Obsidian_Management/attachments/Pasted image 20251005105617.png]]

![[Obsidian_Management/attachments/Pasted image 20251005122645.png|1000]]