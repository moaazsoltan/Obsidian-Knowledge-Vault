---
tags:
  - "#flashcards/software_modelling_and_design/use_cases_1"
aliases: 3055d428-d638-40cd-ac67-f7992661a8ab
created: 2025-11-16 23:00:14
modified: 2026-02-17 11:16:08
visit-later: true
parent:
---
## Requirements Analysis Basics

What core question does requirements analysis answer about a system?
?
It answers: “What does the system do?”
<!--SR:!2025-11-19,1,184-->

During the initial iteration of a project, roughly what percentage of use cases should be clearly defined?
?
Around 10% of the use cases should be clearly defined in the initial iteration.
<!--SR:!2025-11-18,1,201-->

How does requirements analysis help with project scope?
?
It helps prevent scope creep by clearly defining what the system should do.
<!--SR:!2025-11-18,1,191-->

How does requirements analysis improve design quality?
?
It improves object identification and modelling, leading to better system design.
<!--SR:!2025-11-18,1,195-->

How does requirements analysis reduce rework?
?
By enabling early understanding of features and early detection of misunderstandings.
<!--SR:!2025-11-19,1,171-->

How does requirements analysis enhance communication?
?
It aligns the team’s understanding and user expectations about system behaviour.
<!--SR:!2025-11-19,1,202-->


## Types of Requirements

What is a functional requirement?
?
A statement of what the system should do (its functions or services).
<!--SR:!2025-11-18,1,192-->

Give a simple example of a functional requirement.
?
“The system shall allow doctors to record a visit.”
<!--SR:!2025-11-18,1,189-->

What is a non-functional requirement?
?
A quality constraint on the system, such as performance, usability, or security, rather than a specific function.
<!--SR:!2025-11-18,1,189-->

Give two examples of non-functional requirement categories.
?
Performance and usability (other examples: security, UX/UI quality).
<!--SR:!2025-11-18,1,204-->

What is a domain constraint?
?
A business rule, regulation, or domain-specific logic that the system must obey.
<!--SR:!2025-11-19,1,169-->

Give an example of a domain constraint.
?
A Domain constraint is essentially a specific requirement in terms of domain object associations. “A diagnosis must include severity.”
<!--SR:!2025-11-18,1,200-->


## Requirements Analysis in OOAD (Eagles Always See Valleys)

In the mnemonic “Eagles Always See Valleys,” what does each word stand for in requirements work?
?
Elicit, Analyse, Specify, Validate.
<!--SR:!2025-11-18,1,222-->

In requirements work, what does “Elicit” mean?
?
Gather information from stakeholders (for example via interviews, documents, observations).
<!--SR:!2025-11-19,1,202-->

In requirements work, what does “Analyse” mean?
?
Classify, prioritise, and resolve conflicts in the collected requirements.
<!--SR:!2025-11-18,1,210-->

In requirements work, what does “Specify” mean?
?
Document clear and structured requirements (for example in natural language or as use cases).
<!--SR:!2025-11-18,1,191-->

In requirements work, what does “Validate” mean?
?
Review the requirements with stakeholders to check correctness and completeness.
<!--SR:!2025-11-19,1,175-->


## Other Requirements Techniques

What is the purpose of use cases as a requirements technique?
?
To clearly describe scenario-based interactions between (actors) and the system to achieve a goal.
<!--SR:!2025-11-19,1,202-->

What do activity diagrams model?
?
They model workflows and the dynamic behaviour (flow of activities) in the system.
<!--SR:!2025-11-18,1,200-->

What does domain modelling focus on?
?
Identifying key objects/entities in the real-world problem domain and the relationships between them.
<!--SR:!2025-11-18,1,210-->

What do CRC cards help with?
?
They support early design by capturing Classes, their Responsibilities, and their Collaborators.
<!--SR:!2025-11-18,1,204-->


## Actors

In use-case modelling, what is an actor?
?
A person, computer system, or organisation that interacts with the system.
<!--SR:!2025-11-19,1,169-->

What is a primary actor?
?
The main actor whose goals are fulfilled by using the system’s services.
<!--SR:!2025-11-19,1,202-->

Give an example of a primary actor in a Point-of-Sale (POS) system.
?
The cashier.
<!--SR:!2025-11-18,1,204-->

What is a supporting actor?
?
An actor that provides the system with information or services it needs.
<!--SR:!2025-11-18,1,189-->

Give an example of a supporting actor.
?
A credit card authorisation service.
<!--SR:!2025-11-18,1,194-->

What is an offstage actor?
?
An actor that has an interest in the behaviour of the use case but does not directly initiate or support it.
<!--SR:!2025-11-19,1,202-->

Give an example of an offstage actor.
?
A government tax agency interested in sales records.
<!--SR:!2025-11-20,2,189-->


## Use Cases and Scenarios

What is a use case in requirements analysis?
?
A structured story describing a set of interactions between the system and one or more actors to achieve a goal.
<!--SR:!2025-11-18,1,222-->

In what form are use cases ultimately documented?
?
As text documents.
<!--SR:!2025-11-19,1,202-->

What is a scenario (use-case instance)?
?
A specific sequence of actions and interactions between actors and the system.
A scenario is a specific branch of a use case.
- Basic flow x alternative flow
- Happy path x sad path
- typical flow x atypical flow
<!--SR:!2025-11-18,1,200-->

What is the relationship between scenarios and a use case?
?
A scenario is a subset (instance) of a use case; a use case is a collection of success and failure scenarios.
<!--SR:!2025-11-18,1,191-->

What is the main success scenario?
?
The typical “happy path” or basic flow where nothing goes wrong.
<!--SR:!2025-11-19,1,171-->

Give two alternative names for the main success scenario.
?
“Happy path” and “basic flow” (also called “typical flow”).
<!--SR:!2025-11-18,1,222-->

How can you describe a use case in terms of scenarios?
?
A use case is a collection of both success and failure scenarios.
<!--SR:!2025-11-18,1,222-->


## Use Case Formats and Focus

Why should free-form writing be avoided for use cases?
?
Because structured formats are easier to read, less ambiguous, and more consistent.
<!--SR:!2025-11-18,1,200-->

What simple guideline is captured by “KISS” in use case notation?
?
Keep it simple: use a clear, structured, and straightforward format.
<!--SR:!2025-11-19,1,169-->

What are the three main levels of formality for use case descriptions?
?
Brief, casual, and fully dressed.
<!--SR:!2025-11-18,1,222-->

What is a “brief” use case description?
?
A simple outline of the use case without detailed information.
<!--SR:!2025-11-18,1,222-->

What is a “casual” use case description?
?
A paragraph description of the use case, its conditions, and actors, without a rigid template.
<!--SR:!2025-11-19,1,202-->

What is a “fully dressed” use case description?
?
A complete, structured breakdown of the use case including preconditions, postconditions, main success scenario, and extensions.
<!--SR:!2025-11-18,1,189-->

On which system layer is the primary focus of use cases?
?
The application logic and domain object (business) layer.
<!--SR:!2025-11-18,1,222-->

How important is the user interface in classic use-case descriptions?
?
It has only minor focus compared to the business logic.
<!--SR:!2025-11-18,1,222-->

What does the technical services layer represent in the context of use cases?
?
Infrastructure and integration services that support the system.
<!--SR:!2025-11-18,1,222-->


## Fully Dressed Use Case Template

In a fully dressed use case, what is the purpose of the “Use Case ID”?
?
To give the use case a unique identifier.
<!--SR:!2025-11-18,1,222-->

In a fully dressed use case, how should the “Use Case Name” be written?
?
It should start with a verb and describe the goal (for example, “Process Sale”).
<!--SR:!2025-11-18,1,222-->

What is the purpose of the “Preface” section in a fully dressed use case?
?
To give a short introduction stating the purpose and scope in about one sentence.
<!--SR:!2025-11-19,1,190-->

In a fully dressed use case, what does the “Scope” section describe?
?
The system under design (the system boundary for this use case).
<!--SR:!2025-11-19,1,169-->

In a fully dressed use case, what does the “Level” field indicate?
?
Whether the use case is at “user-goal” level or at “sub-function” level.
<!--SR:!2025-11-19,1,181-->

In a fully dressed use case, who is the “Primary Actor”?
?
The principal actor who calls on the system to deliver its services.
<!--SR:!2025-11-18,1,204-->

In a fully dressed use case, what does the “Stakeholders and Interests” section list?
?
Who cares about the use case and what they want from it.
<!--SR:!2025-11-19,1,202-->

What key rule must the use case follow regarding stakeholders’ interests?
?
It must include all and only behaviours that satisfy the stakeholders’ interests.
<!--SR:!2025-11-18,1,195-->

In a fully dressed use case, what are “Preconditions”?
?
Facts that must be true at the start of the use case and are worth telling the reader.
<!--SR:!2025-11-18,1,189-->

How are preconditions treated in the use case flow itself?
?
They are assumed to be true and are not tested within the use case steps.
<!--SR:!2025-11-18,1,191-->

In a fully dressed use case, what is the “Success Guarantee” (postcondition)?
?
What must be true on successful completion of the use case and is worth telling the reader.
<!--SR:!2025-11-18,1,222-->

What requirement must the success guarantee satisfy relative to stakeholders?
?
It should meet the needs of all stakeholders.
<!--SR:!2025-11-19,1,181-->

In a fully dressed use case, what is the “Main Success Scenario” section?
?
The typical, unconditional happy path describing how the use case succeeds if nothing goes wrong.
<!--SR:!2025-11-19,1,174-->

In a fully dressed use case, what are “Extensions”?
?
Alternative paths or flows that describe alternate success or failure scenarios.
<!--SR:!2025-11-18,1,222-->

In a fully dressed use case, what are “Special Requirements”?
?
Related non-functional requirements, such as security or performance constraints for this use case.
<!--SR:!2025-11-18,1,222-->


## Main Success Scenario and Extensions

What key restriction applies to conditions and branching in the main success scenario?
?
Conditions and branching are not included in the main success scenario; they are deferred to the extensions section.
<!--SR:!2025-11-18,1,191-->

How do extension scenarios relate to the main success scenario?
?
They branch off specific steps in the main success scenario.
<!--SR:!2025-11-18,1,200-->

How are extension scenarios usually labelled?
?
By referencing the step number and adding a letter, such as “3a” or “7b”.
<!--SR:!2025-11-18,1,222-->

What information is written after an extension label like “3a”?
?
The condition that causes this branch to occur.
<!--SR:!2025-11-18,1,222-->

What does the wildcard “*” mean in extension notation?
?
It indicates events that can happen at any step or branch in the scenario.
<!--SR:!2025-11-19,1,202-->


## Writing and Managing Use Cases

Why should passive sentences be avoided when writing use cases?
?
Because passive sentences are ambiguous and do not clearly indicate who performs an action.
<!--SR:!2025-11-19,1,169-->

What is the recommended style for sentences in use cases?
?
Use active sentences that clearly identify the actor performing each action.
<!--SR:!2025-11-18,1,222-->

For preconditions and postconditions, what kind of facts should be included?
?
Only facts that are noteworthy and not obvious, to minimise noise.
<!--SR:!2025-11-18,1,189-->

What does a fully dressed Use Case Look like
?
Place Holder
## Iterative Development and Elaboration

Approximately what percentage of project requirements typically change during the project’s lifetime?
?
Around 25% of requirements change during the project lifetime.
<!--SR:!2025-11-19,1,202-->

Why is it impossible to write all use cases at the very beginning of a project?
?
Because requirements change and evolve, and not all use cases are known or stable upfront.
<!--SR:!2025-11-19,1,180-->

In Agile and Unified Process development, when are use cases written or refined?
?
They are written and refined iteratively over multiple iterations.
<!--SR:!2025-11-19,1,180-->

Which use cases are prioritised early in iterative development?
?
Architecturally significant, high business value, and high-risk use cases.
<!--SR:!2025-11-18,1,192-->

What is the main focus of the elaboration phase?
?
Identifying most requirements, defining scope, and focusing on critical elements like core architecture and high-risk high business-value issues.
<!--SR:!2025-11-18,1,210-->

During elaboration, what kinds of activities take place with respect to object orientation?
?
Object-oriented analysis, object-oriented design, and translating designs into code.
<!--SR:!2025-11-19,1,175-->

In Iteration 1 of elaboration, what is a typical focus?
?
Fundamental OO analysis/design and assignment of responsibilities to objects.
<!--SR:!2025-11-19,1,190-->

In Iteration 2 of elaboration, what is a typical focus?
?
Object design and introducing some high-level design patterns.
<!--SR:!2025-11-19,1,202-->

In Iteration 3 of elaboration, what is a typical focus?
?
Architectural analysis and framework design, plus other advanced topics.
<!--SR:!2025-11-19,1,202-->


## Benefits and Uses of Use Cases

How can use cases help elicit requirements?
?
By structuring conversations and scenarios that gather information from stakeholders.
<!--SR:!2025-11-18,1,200-->

How can use cases help analyse requirements?
?
By providing a basis to classify, prioritise, and resolve conflicts about system behaviour.
<!--SR:!2025-11-19,1,169-->

How can use cases help specify requirements?
?
They document clear, scenario-based descriptions of system behaviour that can be referenced by all stakeholders.
<!--SR:!2025-11-19,1,202-->

How can use cases help validate requirements?
?
Stakeholders can review the use cases to check whether they correctly describe the needed behaviour.
<!--SR:!2025-11-18,1,189-->

Why are text-based use cases often preferred over UML interaction diagrams for stakeholders?
?
They are easier to understand, making it easier for stakeholders to contribute to and review them.
<!--SR:!2025-11-19,1,180-->

How do use cases reduce the risk of missing system features?
?
They force explicit consideration of scenarios and stakeholder interests, lowering the risk of overlooking features.
<!--SR:!2025-11-19,1,171-->

How do use cases support design and programming work?
?
They provide a starting point and reference for designing and implementing system behaviour.
<!--SR:!2025-11-19,1,202-->

How can use cases be used for team management?
?
They can be used to assign work items to team members or groups and to monitor project progress.
<!--SR:!2025-11-19,1,184-->

How can use cases be used in testing?
?
They provide natural scenarios that can be turned into test cases and test scripts.
<!--SR:!2025-11-18,1,194-->

Are use cases themselves object-oriented?
?
No, use cases are not object-oriented, but they offer a good starting point for object-oriented analysis and design.
<!--SR:!2025-11-19,1,169-->
