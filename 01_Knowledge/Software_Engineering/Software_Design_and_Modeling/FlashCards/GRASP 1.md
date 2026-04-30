---
tags:
  - "#flashcards/software_modelling_and_design/grasp_1"
aliases: 6cfdee23-420a-490c-ab87-09c0adb2c420
created: 2025-11-16 02:04:08
modified: 2026-02-17 11:16:08
visit-later: true
parent:
---
## Micro vs Macro Development & Steps of Design

What does the micro development process (by Grady Booch) focus on in object-oriented analysis and design (OOA/D)?
?
It focuses on detailed, small-scale design activities around elements, their responsibilities, collaborations, and semantics (the “micro” level of design work).
<!--SR:!2026-01-08,3,193-->

List the four steps of the micro development process by Grady Booch in order.
?
Identify elements;
define element collaboration and responsibilities;
define element relationships;
detail element semantics.
<!--SR:!2026-01-07,2,183-->

In the micro development process, what is the main goal of the “Identify elements” step?
?
To discover problem-domain abstractions (classes/objects), decide which items are of interest, and build a dictionary of significant elements with meaningful names.
<!--SR:!2026-01-08,3,193-->

Outline The Micro Development Process
?
1. Identify Elements
	- Domain Model and Product Dictionary
2. Define Element Collaborations and Responsibilities
	- Assignment of responsibilities, separation of concerns
3. Define Element Relationships
	- Associations (inheritance and aggregation)
4. Detail Element Semantics
	- Classes, objects, methods, attributes
<!--SR:!2026-01-08,3,193-->

In the micro development process, what is established in the “Defining element relationships” step?
?
Associations and structural relationships between classes and objects (including inheritance and aggregation) are established.
<!--SR:!2026-01-08,3,203-->

In the micro development process, what is refined in the “Detailing element semantics” step?
?
The detailed internal structure and semantics of elements, including their responsibilities, attributes, and behavior.
<!--SR:!2026-01-08,3,203-->

What does macro development focus on compared to micro development?
?
Macro development focuses on the large-scale lifecycle phases (requirements, analysis & design, implementation, test, deployment) rather than fine-grained design decisions.
<!--SR:!2026-01-08,3,230-->


## Object Responsibilities: Knowing and Doing

What are the two broad categories of object responsibilities?
?
Knowing responsibilities and doing responsibilities.
<!--SR:!2026-01-08,3,203-->

Give two examples of “doing” responsibilities of an object.
?
- Doing something by itself (e.g., calculations or creating an object)
- Initiating action in other objects (controlling or coordinating their activities).
<!--SR:!2026-01-08,3,203-->

Give three examples of “knowing” responsibilities of an object.
?
Knowing private/encapsulated data
knowing about related objects
knowing about things it can derive or calculate.
<!--SR:!2026-01-08,3,203-->

Why is it important to clearly identify responsibilities of objects during design?
?
Clear responsibilities help define how objects collaborate, improve understandability, and support better separation of concerns and maintainability.
<!--SR:!2026-01-08,3,210-->


## Components of Design & Modularity

What are the main lifecycle components mentioned in the design process after requirements?
?
Analysis & design, implementation, test, and deployment.
<!--SR:!2026-01-06,1,143-->

What is meant by “modular design”?
?
A system that has been decomposed into a set of cohesive and loosely coupled modules.
<!--SR:!2026-01-08,3,193-->

Why is modularity desirable in software design?
?
Because cohesive, loosely coupled modules are easier to understand, maintain, and reuse.
<!--SR:!2026-01-08,3,207-->


## Dieter Rams’ Principles of Good Design

What is the general relevance of Dieter Rams’ principles of good design to software, according to the notes?
?
They are not directly about software, but many of the principles are applicable to software design quality.
<!--SR:!2026-01-08,3,203-->

According to Dieter Rams, what is the relationship between good design and usefulness?
?
Good design makes a product useful.
<!--SR:!2026-01-07,2,189-->

Which Dieter Rams principle emphasizes that design should be clear and self-explanatory?
?
Good design makes a product understandable.
<!--SR:!2026-01-08,3,207-->

Which principle by Dieter Rams warns against deceptive or exaggerated design claims?
?
Good design is honest.
<!--SR:!2026-01-08,3,207-->

Which principle by Dieter Rams highlights the importance of long-term value rather than short-lived trends?
?
Good design is long-lasting.
<!--SR:!2026-01-08,3,214-->

Which principle by Dieter Rams states that design should be minimal rather than overdesigned?
?
Good design is as little design as possible.
<!--SR:!2026-01-16,11,270-->

Which principle by Dieter Rams stresses environmental responsibility in design?
?
Good design is environmentally friendly.
<!--SR:!2026-01-08,3,203-->


## Design Principles & Software Design Patterns

How are design principles best described?
?
Basic advice or guidelines for object-oriented design decisions.
<!--SR:!2026-01-11,6,223-->

Give two example design principles.
?
- Model–view separation;
- Favor composition over inheritance
- Assign responsibilities so that coupling remains low.
<!--SR:!2026-01-08,3,218-->

What is a software design pattern?
?
A named and well-known problem/solution pair that can be applied in new contexts in software design.
<!--SR:!2026-01-08,3,230-->

Why do designers use software design patterns?
?
To reuse proven solutions, create flexible and reusable designs, and benefit from the shared vocabulary patterns provide.
<!--SR:!2026-01-08,3,214-->

What benefit do pattern names provide to designers?
?
They form a common language so a single word or phrase (e.g., controller, adapter) can convey a rich, shared solution concept.
<!--SR:!2026-01-08,3,230-->

Which two well-known pattern sets are mentioned in the notes?
?
GRASP patterns and GoF (Gang of Four) design patterns.
<!--SR:!2026-01-08,3,230-->

What is GRASP (General Responsibility Assignment Software Patterns)?
?
A collection of principles and basic patterns about assigning responsibilities, composed by Craig Larman as a learning aid but applicable to real projects.
<!--SR:!2026-01-08,3,193-->


## Origin of Design Patterns (Christopher Alexander)

Which field originally introduced the idea of patterns that influenced software design patterns?
?
Architecture.
<!--SR:!2026-01-08,3,203-->

According to Alexander, what do good architectural patterns have in common across different buildings?
?
They share structural similarities when they solve similar problems and are of high design quality, even if they look different.
<!--SR:!2026-01-08,3,230-->

What key question did Alexander study that is also relevant to software design?
?
“What is present in a good quality design that is not in a poor quality design?”
<!--SR:!2026-01-08,3,193-->

## GRASP Overview

List the nine GRASP patterns.
?
Controller; Creator; Information Expert; Low Coupling; High Cohesion; Polymorphism; Pure Fabrication; Indirection; Protected Variations.
<!--SR:!2026-01-08,3,214-->

What is the main focus of GRASP patterns?
?
They focus on assigning responsibilities to objects in a way that yields good design qualities (such as low coupling and high cohesion).
<!--SR:!2026-01-08,3,203-->

Why are GRASP patterns presented in the course notes?
?
As learning aids to teach responsibility assignment principles that can also be applied to industrial software projects.
<!--SR:!2026-01-08,3,203-->


## Model–View Separation Principle

What does the Model–View Separation principle forbid regarding UI and non-UI objects?
?
Directly coupling non-UI (business) objects to UI objects, and placing application logic inside UI methods.
<!--SR:!2026-01-08,3,214-->

Under Model–View Separation, what should UI objects primarily be responsible for?
?
Initializing UI elements, receiving UI events (e.g., button clicks), and delegating application logic to non-UI/domain objects.
<!--SR:!2026-01-08,3,193-->

Give one motivation for using the Model–View Separation principle related to parallel development.
?
It allows separate development of the model (domain layer) and user interface layers.
<!--SR:!2026-01-08,3,230-->

Give one motivation for Model–View Separation related to requirement changes.
?
It minimizes the impact of user interface changes on the domain layer.
<!--SR:!2026-01-08,3,214-->

How does Model–View Separation support multiple presentations of data?
?
It decouples the domain layer from presentation (views), so multiple different views can present the same model.
<!--SR:!2026-01-08,3,193-->

Why does Model–View Separation make it easier to port applications to different UI frameworks?
?
Because the model layer can be reused independently of the UI, making it easier to replace or change the UI framework.
<!--SR:!2026-01-07,2,189-->


## GRASP: Controller

In the GRASP Controller pattern, what is the core design problem being addressed?
?
Which first object beyond the UI layer should receive and coordinate (“control”) a system operation.
<!--SR:!2026-01-07,2,190-->

What is the main role of a controller object according to the GRASP pattern?
?
To receive system operation messages from the UI layer and delegate them to appropriate domain or service objects.
<!--SR:!2026-01-08,3,203-->

Why is a controller described as a “facade” on the domain layer from the UI perspective?
?
Because it provides a unified entry point that hides internal domain complexity from the UI and forwards requests to domain objects.
<!--SR:!2026-01-06,1,163-->

What is a “Facade Controller” in GRASP?
?
A controller that represents the overall system, a root object, a device, or a major subsystem, and handles multiple system operations.
<!--SR:!2026-01-08,3,203-->

What is a “Session Controller” in GRASP?
?
A controller that represents a particular use case or session, handling the system operations within that specific scenario.
<!--SR:!2026-01-08,3,210-->

When is using a Session Controller particularly suitable?
?
When there are many system operations and responsibilities need to be distributed to keep each controller lightweight and focused.
<!--SR:!2026-01-08,3,230-->

Should the controller itself perform the domain work?
?
No. The controller should coordinate and delegate; it should not perform the detailed domain operations itself.
<!--SR:!2026-01-08,3,203-->


## GRASP: Creator

What fundamental design question does the GRASP **Creator** pattern address?
?
Who should be responsible for creating a new instance (object) of a given class?
<!--SR:!2026-01-08,3,193-->

According to the Creator pattern, when should class B be responsible for creating instances of class A based on composition/aggregation?
?
When B contains or compositely aggregates A (so if B is destroyed, A is also destroyed).
<!--SR:!2026-01-08,3,207-->

According to Creator, when does “B records A” suggest that B should create instances of A?
?
When B needs to store or record references to A objects, making B a natural creator of A.
<!--SR:!2026-01-08,3,203-->

According to the Creator pattern, how does “B closely uses A” justify B creating A?
?
Because frequent use suggests a strong relationship, so letting B create A can reduce coupling and improve clarity.
<!--SR:!2026-01-08,3,214-->

What does it mean that B “has the initializing data for A,” and how does that support choosing B as creator of A?
?
B already holds the data needed to initialize A correctly, so having B create A avoids extra dependencies or data passing.
<!--SR:!2026-01-08,3,193-->


## GRASP: Information Expert

What is the core question addressed by the Information Expert pattern?
?
How should responsibilities in general be assigned to objects?
<!--SR:!2026-01-08,3,218-->

On what basis should you assign responsibilities to objects in the Information Expert pattern?
?
Assign a responsibility to the class that has the information necessary to fulfil that responsibility.
<!--SR:!2026-01-07,2,187-->

Why is Information Expert considered a “fundamental guiding principle” of object design?
?
Because it reflects the intuition that objects should do tasks related to the information they already know, leading to natural and maintainable designs.
<!--SR:!2026-01-08,3,203-->

According to the notes, if there is no appropriate design (software) class yet, where should you look for an Information Expert?
?
In the domain model, and then create a corresponding software class and assign the responsibility to it.
<!--SR:!2026-01-08,3,218-->

Why might an expert object delegate part of its responsibility to other objects?
?
Because it may need information that other objects know, so it collaborates by asking them while still coordinating the overall task.
<!--SR:!2026-01-08,3,214-->


## GRASP: Low Coupling

Definition of coupling
?
As a measure of how strongly one element is connected to or dependent on another.
<!--SR:!2026-01-08,3,203-->

Give examples of how class X can be coupled to class Y.
?
- X has an attribute of type Y-
X calls methods of a Y object
- X’s methods use Y as a parameter, local variable, or return type
- X is a subclass of Y
- X implements interface Y.
<!--SR:!2026-01-08,3,230-->

Why is high coupling considered undesirable?
?
Because changes in other classes more easily affect the class, it becomes harder to understand in isolation, and harder to reuse without many dependencies.
High Dependency | High change Impact | Low re-usability
<!--SR:!2026-01-08,3,214-->

What design problem does the Low Coupling pattern address?
?
How to support low dependency, low change impact, and increased reuse in a design.
<!--SR:!2026-01-08,3,214-->

What approach can be used to implement low coupling?
?
Assign responsibilities in such a way that coupling remains low, and use this principle to consider alternative designs for high-coupling.
<!--SR:!2026-01-08,3,203-->

Why does Low Coupling make classes more reusable?
?
Because they depend on fewer other classes, so they can be used in more contexts without bringing in many additional dependencies.
<!--SR:!2026-01-08,3,207-->

Why does Low Coupling simplify understanding a class?
?
Because the class interacts with fewer other classes, so its behavior can be understood without tracking many external relationships.
<!--SR:!2026-01-08,3,193-->


## GRASP: High Cohesion

How is cohesion (specifically functional cohesion) defined in the notes?
?
As a measure of how strongly related and focused the responsibilities of a class are.
<!--SR:!2026-01-08,3,214-->

What characterises a class with high cohesion?
?
It has a relatively small number of methods with highly related functionality and does not do too much work.
<!--SR:!2026-01-07,2,173-->

What characterizes a class with low cohesion?
?
It does many unrelated things or takes on too many responsibilities.
<!--SR:!2026-01-07,2,183-->

Why is a class with low cohesion undesirable?
?
- Harder to understand
- Lowers re-usability
- Harder to maintain
- Higher Change Impact
<!--SR:!2026-01-14,9,243-->

What is the main problem that the High Cohesion pattern addresses?
?
How to keep objects focused, understandable, and manageable.
Making sure classes are not convoluted / bloated by keeping objects focused, understandable, and manageable.
<!--SR:!2026-01-08,3,193-->

How can High Cohesion be implemented?
?
Assign responsibilities in a way that ensures high cohesion, and use this principle to evaluate design alternatives when low cohesion occurs
<!--SR:!2026-01-07,2,183-->

How does High Cohesion relate to responsibility delegation?
?
If a required task is large or diverse, a cohesive class should collaborate and delegate parts to other classes instead of doing everything itself.
<!--SR:!2026-01-08,3,230-->

What real-world analogy is used in the notes to explain High Cohesion?
?
A person taking on too many unrelated responsibilities becomes ineffective, just like a bloated, incohesive class.
<!--SR:!2026-01-08,3,203-->


## Additional Principles: Low Representational Gap & Separation of Concerns

What is meant by “low representational gap” between the real world and software?
?
Designing software classes that closely reflect real-world domain concepts in name, information, and responsibilities.
<!--SR:!2026-01-08,3,230-->

Why does a low representational gap improve understandability?
?
Because developers can more easily map domain ideas to software classes when their names and responsibilities are similar.
<!--SR:!2026-01-08,3,203-->

What is the basic idea behind the “separation of concerns” principle?
?
Do not combine responsibilities about different concerns (features/aspects) in the same class. This promotes low cohesion
<!--SR:!2026-01-08,3,230-->

Give two example concerns that should be separated according to the notes.
?
- UI, data access, and business model
- calculating sale totals, credit card operations, and inventory operations. (Any two of these.)
<!--SR:!2026-01-08,3,203-->

Why should the class representing a Sale not contain database or inventory methods?
?
Because those are different concerns; mixing them would violate separation of concerns and reduce cohesion.
<!--SR:!2026-01-08,3,203-->

How is the Model–View Separation principle described as a special case of Separation of Concerns?
?
It specifically separates UI concerns from domain (model) concerns, preventing UI logic from mixing with business logic.
<!--SR:!2026-01-08,3,207-->


## Summary of Design Principles So Far

List the GRASP patterns explicitly summarized in the “Design Principles so far” section.
?
Controller; Creator; Information Expert; Low Coupling; High Cohesion.
<!--SR:!2026-01-08,3,230-->

How is the Controller pattern summarized in the “Design Principles so far” section?
?
Put a controller object between layers to receive system operations from one layer and delegate them to objects in the other.
<!--SR:!2026-01-08,3,207-->

How is the Creator pattern summarized in the “Design Principles so far” section?
?
It provides an answer to “Who creates object X?” using citeria such as containment, recording, close use, composite aggregation or having initialization data.
<!--SR:!2026-01-08,3,198-->

How is Information Expert summarised?
?
Assign responsibility to the class that has the information necessary to fulfil that responsibility.
<!--SR:!2026-01-08,3,214-->

How is Low Coupling summarized in the “Design Principles so far” section?
?
Assign responsibilities in such a way that coupling between classes remains low.
<!--SR:!2026-01-08,3,203-->

How is High Cohesion summarized in the “Design Principles so far” section?
?
A class with high cohesion has a relatively small number of highly related methods and does not do too much work. Not convoluted
<!--SR:!2026-01-08,3,214-->

How can “modular design” be summarised?
?
A design property where the system is decomposed into cohesive, loosely coupled modules, improving maintainability and reuse.
<!--SR:!2026-01-25,20,258-->
