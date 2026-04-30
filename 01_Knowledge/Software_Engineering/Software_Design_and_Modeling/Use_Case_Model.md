---
tags:
aliases: 754e9196-7538-4817-a4b4-096e5b31ecf4
created: 2025-10-21 19:16:08
modified: 2026-02-09 14:21:15
visit-later: true
parent:
---
# Use_Case_Model

During initial iteration roughly only 10% of use cases should be clearly defined.

## Requirement Analysis
> Answers the question: What does the system do?

### Why
Prevent Scope Creep
Improves design: Better object identification & Modelling
Reduces rework: Early understand of features and detect of misunderstandings
Enhances communication: Algins team understanding and user expectations
##  Types of requirement

| Type              | Description                          | Example                                              |
| ----------------- | ------------------------------------ | ---------------------------------------------------- |
| Functional        | What the system should do            | "The system shall allow doctors to record a visit"   |
| Non-Function      | Qualtiy constraints                  | Performance, Usability Security. No function. UX/UI. |
| Domain Constraint | BUsiness rules / regulations / logic | "A diagnosis must include severity"                  |

## Requirements Analysis in OOAD

> **E**agles **A**lways **S**ee **V**alleys
1. **Elicit** : Gather info from stakeholders (interviews, documents, observations)
2. **Analyse**: Classify, prioritise and resolve conflicts in requirements
3. **Specify**: Document clear and structured requirements (Natural languages or use cases)
4. **Validate**: Review with stakeholders for correctness
### Other Techniques
| Technique         | Description                                                     |
| ----------------- | --------------------------------------------------------------- |
| Use **Cases**     | Describe interactions between users and system (scenario-based) |
| Activity Diagrams | Model workflows and behavior of the system                      |
| Domain Modeling   | Identify key objects/entities and their relationships           |
| CRC Cards         | Help in early design: Class, Responsibilities, Collaborators    |

## Actor
> A person, computer system or organisation that interacts with the system

### Types of actors
**Primary**: main use who goals are fulfilled by using the services of the system. (Cashier in a POS system)
**Supporting actor**: Provides system with information. Credit card authorisation service. Could be a computer system, person or orgainsation
**Offstage actor**: has an interest int he behaviour of the use case but neither of the above. Government tax agency

## Use Cases and Scenarios

**Use cases** are essentially structured stories that outlines a set of interactions between a system and one or more actors to achieve a certain goal. They are ultimately text documents
**Scenarios** (**Use Case Instance**) on the other hand is a specific sequence of actions and interactions between actors and the system. Example: Buying a ticket and failing to find seats are two different scenarios.  $scenario \subseteq use case$
Main Success **Scenario**: Also known as happy path or basic flow where nothing goes wrong.


Therefore a use case of a collection of success and failure scenarios.

## Notation: Use Case Formats
Avoid free form. Use a structured format.  **KISS**
### Use Case formats
Three different levels of formality: 
- Brief: Simple outline of the use case excluding specific information
- Casual: A paragraph description of each use case, its conditions and actors without a specific structure
- Fully dressed: This is the primary format that is followed and it includes a complete structured breakdown of each use case with post and pre conditions.

### Use Case Focus
While a system is compiled of:
- User Interface - Minor Focus
- Application Logic and Domain Object Layer (Business Layer) - Explore how to design objects
- Technical Service Layer - Integration / infrastructure

The primary focus of use cases is application logic and domain object layer.
### Fully dressed Template

| Use Case Section                       | Comment                                                                                                                                                 |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Use Case ID**                        | Use Case Unique ID                                                                                                                                      |
| **Use Case Name**                      | Start with a verb.                                                                                                                                      |
| **Preface**                            | A short intro Purpose + scope. 1 Sentence                                                                                                               |
| **Scope**                              | The system under design.                                                                                                                                |
| **Level**                              | “user-goal” or “sub-function”                                                                                                                           |
| **Primary Actor**                      | Calls on the system to deliver its services. Principal Actor                                                                                            |
| **Stakeholders and Interests**         | Who cares about this use case, and what do they want? The use case ust include all and only behaviours related to satisfying the stakeholders interests |
| **Preconditions**                      | What must be true on start, and worth telling the reader? What must be confirmed before a scenario begins                                               |
| **Success Guarantee** (Post Condition) | What must be true on successful completion, and worth telling the reader.                                                                               |
| **Main Success Scenario**              | Happy Path. A typical, unconditional happy path scenario of success.                                                                                    |
| **Extensions**                         | Alternatives paths, flows. Alternate scenarios of success or failure.                                                                                   |
| **Special Requirements**               | Related non-functional requirements. (Security / Performance)                                                                                           |
|                                        |                                                                                                                                                         |


### Full Dressed Use-Case Example

![[01_Knowledge/Software_Engineering/Software_Design_and_Modeling/Fully_Dressed_Use_Case_Example|350]]


## Further Use Case Explanations
### Stakeholders and interests List
- Set boundaries as to what the system should do.
- All actions related to satisfying stakeholders interests
- Starting with stakeholders and their interests it serves as a structure to inform us what the detailed responsibilities of the system should be.
### Preconditions
- What must always be confirmed before a scenario has begun
- Not tested within use case; assumed to be true

### Success guarantees (post-conditions)
- States what must be valid upon completion of use case (Main or alternate scenarios)
- The guarantee should meet all the needs of all stakeholders
- Appropriate paths must exist in the use case to satisfy these conditions

### Main Success Scenario (Base Flow)
- AKA Happy Scenario, Basic Flow, Typical Flow
- The path IF everything runs normally.
- Doesn't include conditions or branching
- All conditional or branch statements are deferred to the Extensions Section
### Extensions (Alternate Flows)
- Indicate other scenarios and branches both success and failure
- Extension Scenarios are branches of the main success scenario and are notated according to the step it branch out from (1...N)
- After the label we write the condition that causes this branch
	- Examples 
		- 3a. Invalid Item ID (Not found in the system)
			1. Systems Signals an error
			2. ...cont'd
		- Step 7: Payment can be by credit card
			- 7b. Paying by credit card
- Wildcard(`*`) can be used to indicate events that happen at any branch.

## Guidelines for writing use cases
### Use Active sentences
- Clarify who does that
- Passive sentences are ambiguous
- Post and pre conditions are for stating things that are noteworthy and not obvious. Minimise noise.
### It isn't possible to write all use cases at the beginning for a project
> As per Agile and Unified process development Use cases will be written in iterations. (architecturally significant, high business value, high risk)
- 25% of project requirements change during its life time
- Design and implementation of use cases can occur over multiple iterations

![[01_Knowledge/Software_Engineering/Software_Design_and_Modeling/OOAD/Unified_Process_Phases#Elaboration]]

## UML Interactions Diagrams
- We can express use cases also as UML interaction diagrams
- However, writing use cases as text is always more preferable

![[Obsidian_Management/attachments/Pasted image 20251113211703.png|450]]

## Benefits of Use Cases
- Easy to understand. Customers are contribute to and review
- Lower risk of missing some features of the system
- Without use cases it is hard to design and program
- Used to assign jobs to team members or groups
- Monitor Project progress
- Provide test cases. play Scenarios of use cases
- Use cases are not object oriented but offer a good starting point for OOD/A