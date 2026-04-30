---
tags:
  - "#flashcards/software_modelling_and_design/domain_model_1"
aliases: 9a8953f2-523a-4ba4-a0a4-55e352286870
created: 2025-11-18 19:57:43
modified: 2026-02-17 11:16:08
visit-later: true
parent:
---
# Domain_Model_Flash_Cards



What is a domain model in the context of software development?
?
A domain model is a conceptual model of the real-world problem domain that captures real-world concepts, their relationships, and properties, rather than software implementation details.
<!--SR:!2025-12-30,1,198-->

What are the three main kinds of things that a domain model typically shows?
?
1. conceptual classes (domain objects)
2. associations between conceptual classes
3. attributes of those classes.
<!--SR:!2025-12-30,1,148-->

Why is a domain model said to reduce the “representational gap” between the real world and the software system?
?
Because it uses concepts, names, and relationships taken from the real-world domain so that the software design closely reflects the way stakeholders think about the problem space.
<!--SR:!2025-12-30,1,168-->

How does the domain (analysis) model relate to the software (design) model?
?
The domain (analysis) model and the software (design) model are not identical, but they are similar; the design model is inspired by the domain model so that the gap between analysis and implementation remains small.
<!--SR:!2025-12-30,1,190-->

What is the main purpose of a domain model in requirements analysis?
?
Its main purpose is to help understand the real-world system and provide a conceptual basis for defining software classes and responsibilities at the design level.
<!--SR:!2025-12-30,1,148-->

In what notation are domain models most commonly presented?
?
Domain models are commonly presented using UML class diagrams that show conceptual classes, associations, and attributes.
<!--SR:!2025-12-30,1,168-->

A ==domain model== is a conceptual model of the real-world problem domain, not the software implementation.
<!--SR:!2025-12-31,2,182-->

A key benefit of having a domain model is lowering the ==representational gap== between the real world and the software system.
<!--SR:!2025-12-30,1,162-->

The domain (analysis) model and the software (design) model should be similar but not necessarily ==identical==.
<!--SR:!2025-12-31,2,202-->

Domain models act as a source when defining the names and responsibilities of ==software classes== at the design level.
<!--SR:!2025-12-30,1,182-->

UML class diagrams representing domain models focus on ==real-situation conceptual classes== rather than software artifacts.
<!--SR:!2025-12-30,1,174-->


## Section: Creating Domain Models & Conceptual Classes

What are the main steps to develop a domain model from requirements?
?
1. Find conceptual classes (Mapmaker's approach or look for nouns)
2. Add associations and attributes (look at verbs)
3. Draw them as classes in a UML class diagram, possibly reusing or modifying existing models.
<!--SR:!2025-12-30,1,148-->

What is meant by a “conceptual class” in a domain model?
?
A conceptual class is a representation of a real-world concept, object, or thing in the problem domain, including its properties and relationships, without describing software implementation details.
<!--SR:!2026-01-02,4,202-->

Why is domain analysis necessary before creating a domain model?
?
Because domain analysis helps us deeply understand the problem domain and its concepts so that the domain model accurately reflects real-world structures and behaviours.
<!--SR:!2026-01-02,4,194-->

What three strategies are mentioned for discovering conceptual classes?
?
1. noun phrase identification from text such as use cases
2. using a category list of common domain concepts
3. reusing or modifying existing domain models.
<!--SR:!2025-12-31,2,189-->

How does the noun phrase identification strategy work for finding conceptual classes?
?
We scan textual descriptions of the domain (such as use cases) for nouns and noun phrases and treat them as candidate conceptual classes or attributes.
<!--SR:!2025-12-31,2,213-->

Why is it not enough to simply keep every noun phrase as a conceptual class?
?
Because some noun phrases are redundant, outside the system scope, or better represented as simple attributes, so they must be filtered and refined.
<!--SR:!2025-12-30,1,210-->

What is the purpose of using a category list when finding conceptual classes?
?
A category list provides common concept types (like roles, places, transactions, etc.) that help systematically identify missing or overlooked conceptual classes in the application domain.
<!--SR:!2025-12-31,2,210-->

Why might we want to reuse or modify existing published domain models?
?
Because published models for common domains (e.g., inventory or finance) can save effort, provide well-tested structures, and improve the quality and completeness of our own domain model.
<!--SR:!2025-12-30,1,195-->

In noun phrase identification, we scan ==use case or textual descriptions== for nouns and noun phrases as candidate conceptual classes.
<!--SR:!2025-12-30,1,182-->

If several different noun phrases refer to the same underlying concept, we should keep only one and choose the ==more descriptive== name.
<!--SR:!2025-12-31,2,210-->

Conceptual classes that lie outside the ==system scope== should be ignored in the domain model.
<!--SR:!2026-01-07,2,168-->

Some noun phrases are not conceptual classes but represent simple stored data that should be modeled as ==attributes== instead.
<!--SR:!2025-12-30,1,162-->

Using a ==category list== helps us systematically define conceptual classes by checking common types of domain concepts.
<!--SR:!2025-12-30,1,154-->

Published domain models for areas like inventory, health, or finance can be ==reused or modified== instead of being created from scratch.
<!--SR:!2025-12-31,2,174-->


## Section: Mapmaker Approach & Naming

What is the “mapmaker approach” to creating a domain model?
?
It is an approach that views the domain model like a map of the territory, emphasizing using existing domain names, excluding irrelevant details, and not inventing concepts that are not truly present in the domain.
<!--SR:!2026-01-02,4,188-->

Why should we “use existing names in the territory” when naming conceptual classes and attributes?
?
Because using domain vocabulary (the existing names stakeholders use) keeps the model understandable, consistent with real-world terminology, and easier to validate with domain experts.
<!--SR:!2025-12-31,2,213-->

Why does the mapmaker approach advise excluding irrelevant features?
?
Because irrelevant features clutter the model with details that are not important to the problem being solved, making it harder to focus on essential concepts and relationships.
<!--SR:!2025-12-30,1,182-->

What does it mean to “not add things that aren’t there” when building a domain model?
?
It means we should not introduce artificial concepts or features that are not part of the actual problem domain, but instead stay faithful to what really exists in that domain.
<!--SR:!2025-12-31,2,194-->

What are description (specification) classes in a domain model?
?
Description (specification) classes are conceptual classes whose main purpose is to store descriptive data that should persist beyond transient events, even if they are not explicitly mentioned in use cases.
<!--SR:!2026-01-13,8,234-->

Why might some description classes not appear in the use cases?
?
Because use cases focus on interactions and events, while description classes can represent underlying data structures that exist regardless of whether they are directly mentioned in those interactions.
<!--SR:!2025-12-31,2,202-->

The guideline “Use existing names in the territory” means we should use the ==vocabulary of the domain== for conceptual classes and attributes.
<!--SR:!2025-12-30,3,233-->

The mapmaker guideline “Exclude irrelevant features” means we should omit concepts that do not play any ==noteworthy role== in the problem being modeled.
<!--SR:!2026-01-02,4,202-->

The mapmaker principle “Don’t add things that aren’t there” tells us not to model concepts that are not present in the ==actual problem domain==.
<!--SR:!2025-12-30,1,168-->

Description (specification) classes store data that should exist ==beyond ephemeral events or temporary objects==.
<!--SR:!2025-12-30,1,153-->

Even if not mentioned in use cases, some description classes belong in the domain model because their data must ==persist independently of specific interactions==.
<!--SR:!2025-12-30,1,173-->


## Section: Associations & Multiplicity

In a domain model, what is an association?
?
An association is a relationship between conceptual classes that indicates a meaningful connection or linkage between their instances.
<!--SR:!2025-12-30,1,182-->

Why are associations in a domain model not the same as function calls between software classes?
(Important)
?
Because associations represent static conceptual relationships in the problem domain, not dynamic invocation of methods or software control flow.
<!--SR:!2025-12-30,1,182-->

Why are associations in a domain model usually considered bidirectional?
?
Because, conceptually, each related class can often be described in terms of the other (e.g., a Register records a Sale, and a Sale is recorded by a Register), so both directions are meaningful.
<!--SR:!2025-12-30,1,154-->

How can we discover associations from use cases?
?
We can look for **verbs and verb** phrases in use cases that express relationships between concepts and map those verbs to associations between the corresponding conceptual classes.
<!--SR:!2026-01-02,4,194-->

Besides scanning use cases, what is another way to find associations?
?
We can consult “common associations” lists that suggest typical relationships (such as ownership, containment, or participation) that might apply in the domain.
<!--SR:!2025-12-30,1,162-->

What is multiplicity in the context of associations?
?
Multiplicity specifies how many instances of one class can be associated with one instance of another class at a particular moment.
<!--SR:!2025-12-30,1,210-->

Why is multiplicity important for understanding the requirements?
?
Because it captures quantitative constraints (such as “one student takes many courses”) that strongly influence system behavior, data structures, and integrity rules.
<!--SR:!2026-01-12,7,250-->

From where should we derive the multiplicity numbers for an association?
?
Multiplicity numbers should be obtained from stakeholder requirements and domain knowledge about how many instances can or must be linked in reality.
<!--SR:!2025-12-30,1,148-->

An ==association== is a relationship between classes that indicates a meaningful connection between their instances.
<!--SR:!2025-12-30,1,169-->

In a domain model, associations are mostly ==bidirectional== because both directions of the relationship often make sense conceptually.
<!--SR:!2025-12-31,2,194-->

The statement “Register records current sale, and current sale is recorded by Register” exemplifies a ==bidirectional association==.
<!--SR:!2025-12-30,1,193-->

Multiplicity describes how many instances of one class can be associated with ==a single instance of another class== at a given time.
<!--SR:!2025-12-30,3,250-->

Multiplicity values should be chosen based on the ==requirements and expectations of stakeholders==, not arbitrarily.
<!--SR:!2025-12-31,4,202-->

A typical multiplicity example is “one student takes one or more courses” and “one course is taken by ==many students==.”
<!--SR:!2025-12-30,3,233-->


## Section: Attributes in Domain Models

What are attributes in a domain model?
?
Attributes are simple, stored properties of conceptual classes that represent real-world data such as numbers, text, dates, or flags.
<!--SR:!2025-12-30,1,169-->

How should we identify attributes of conceptual classes?
?
bY looking for properties that must be remembered for each conceptual class, such as IDs, registration numbers, or timestamps.
<!--SR:!2025-12-31,2,213-->

Why should attributes generally be primitive data types in a domain model?
?
Because attributes are meant to capture simple values; if the data is complex and has its own structure or behavior, it should be modeled as a separate conceptual class instead.
<!--SR:!2025-12-31,2,213-->

What caution should we observe when deciding whether something is an attribute or a conceptual class?
?
If the candidate concept has its own properties and behavior, it should be modeled as a separate conceptual class, not as a simple attribute.
<!--SR:!2025-12-30,1,210-->

Why are real-world attributes, not software data structures, emphasized in domain models?
?
Because the domain model focuses on the real-world problem domain, so attributes should represent properties that exist in reality, not implementation-specific data structures.
<!--SR:!2026-01-02,4,188-->

Attributes in a domain model should represent ==real-world properties== of conceptual classes.
<!--SR:!2025-12-30,1,210-->

Attributes are appropriate for data that requirements suggest or imply we need to ==remember over time==.
<!--SR:!2025-12-30,1,162-->

Typical attribute types in a domain model are simple primitives such as ==numbers, characters, strings, or booleans==.
<!--SR:!2025-12-30,1,210-->

If a concept has its own properties and behavior, it should be modeled as a ==separate conceptual class== rather than as an attribute.
<!--SR:!2025-12-30,1,168-->

In a POS system, things like IDs, registration numbers, or sale times are typical examples of ==attributes that must be stored==.
<!--SR:!2025-12-30,1,193-->


## Section: Operation Contracts & Postconditions

Why are use cases and domain models sometimes not enough for complex systems?
?
Because they may lack the precision needed to describe detailed system behavior for complex operations, making it hard to fully understand changes to the domain state.
<!--SR:!2025-12-30,1,193-->

What is the main role of operation contracts?
?
Operation contracts supplement use cases by precisely describing how complex operations change the state of domain objects.
<!--SR:!2025-12-30,1,168-->

For which kinds of operations are operation contracts typically written?
?
They are written for complex or significant system operations in use cases
<!--SR:!2025-12-30,1,193-->

What question about the system does an operation contract answer?
?
It answers “What happens to the system’s domain objects when this operation has completed?” in terms of changes in their state.
<!--SR:!2025-12-31,2,198-->

What are the standard sections of an operation contract format?
?
Typical sections are:
- contract number and name
- operation name and parameters (signature)
- reference to the related use case
- preconditions
- post-conditions.
<!--SR:!2025-12-30,1,193-->

In an operation contract, what are preconditions?
?
Preconditions are conditions that must already be true in the system’s state before the operation can validly execute.
<!--SR:!2026-01-02,4,213-->

In an operation contract, what are postconditions?
?
Postconditions are descriptions of the changes in the state of domain objects (instances, attributes, and associations) that are true after the operation completes.
<!--SR:!2025-12-30,1,198-->

Why should postconditions describe “what” rather than “how”?
?
Because operation contracts focus on the results in the domain model, not on implementation steps or algorithms; they specify final state, not the procedure to achieve it.
<!--SR:!2025-12-30,3,233-->

Why should postconditions be written in past tense?
?
Writing in past tense reinforces that they describe a state that is true after the operation has finished, like an observation of completed effects.
<!--SR:!2026-01-02,4,202-->

What analogy is used to explain how to think about postconditions?
?
The analogy is taking a picture of the system state before the operation, closing the curtain while the operation executes, then taking another picture after and describing the differences as postconditions.
<!--SR:!2025-12-31,2,202-->

Operation contracts provide a more precise description of ==system behavior== for complex operations than use cases alone.
<!--SR:!2026-01-08,3,230-->

An operation contract describes the changes in the ==state of domain model objects== once the related operation has completed.
<!--SR:!2025-12-31,2,215-->

Operation contracts are another way to identify the system’s ==responsibilities== by making required state changes explicit.
<!--SR:!2025-12-30,1,169-->

Postconditions are not actions but ==observations== about what is true of domain objects after the operation.
<!--SR:!2026-01-02,4,213-->

When writing postconditions, we should focus on ==what changed in instances, attributes, and associations==, not on implementation steps.
<!--SR:!2025-12-31,2,193-->

The “before and after picture” analogy highlights that postconditions describe only the ==difference in state== after the operation completes.
<!--SR:!2025-12-30,1,168-->

Postconditions should be expressed in ==past tense== to emphasize that they describe the system after the operation has been carried out.
<!--SR:!2025-12-30,1,183-->

## Section: Domain Modelling Artefacts

What is the purpose of a glossary artefact in domain Modelling?
?
A glossary records key domain terminology so that all stakeholders share a common understanding of important terms.
<!--SR:!2025-12-31,2,193-->

What does a product dictionary contain and how does it typically evolve over time?
?
A product dictionary contains all significant classes and objects in the domain, using meaningful names that imply their semantics, and it expands as development proceeds and more concepts are discovered.
<!--SR:!2025-12-30,1,182-->

How does a category list support the identification of conceptual classes?
?
A category list provides a set of common categories that guide analysts to define conceptual classes in the application domain by checking which categories are relevant.
<!--SR:!2025-12-30,1,169-->

What kind of information is captured in a data dictionary artefact?
?
A data dictionary records definitions of data types and documents requirements related to the data, such as allowed ranges, formats, and validation rules.
Stores data validation information such as: allowed ranges, formats, and validation rules.
<!--SR:!2025-12-31,2,174-->

The artefact that lists the key terminology used in the problem domain is the ==glossary==.
<!--SR:!2025-12-30,1,168-->

A product dictionary consists of all significant ==classes and objects== named in a way that reflects their semantics.
<!--SR:!2026-01-07,2,174-->

A category list helps define conceptual classes in the application domain using a predefined list of common ==categories==.
<!--SR:!2025-12-31,2,168-->

The artefact that defines data types and captures validation-related requirements is the ==data dictionary==.
<!--SR:!2026-01-02,4,188-->

The artefact resposible for defining persistent data storage and such as databases is called ==data model=

## Section: Types of Classes

What is a conceptual class in the context of domain Modelling?
?
A conceptual class belongs to the domain model and represents real-world objects or things in the domain of interest, independent of software implementation details.
<!--SR:!2025-12-30,1,182-->

What is a software class and what does it represent?
?
A software class a language agnostic representation of a software component, describing its responsibilities and behaviour in the software design
<!--SR:!2025-12-31,2,213-->

What is an implementation class?
?
An implementation class is a concrete class written in a specific object-oriented programming language, such as Java, that realizes a software class in code.
<!--SR:!2025-12-31,2,188-->

How does a conceptual class differ from an implementation class?
?
A conceptual class models real-world domain concepts at an analysis level, while an implementation class is the actual coded realization in a particular programming language.
<!--SR:!2025-12-31,2,182-->

A conceptual class belongs to the ==domain model== and represents real-world objects or things in the domain of interest.
<!--SR:!2025-12-30,1,174-->

A ==software class== represents a specification or perspective of a software component in the software design.
<!--SR:!2026-01-02,4,188-->

An implementation class is a class implemented in a specific ==object-oriented programming language== such as Java.
<!--SR:!2025-12-30,1,168-->

Conceptual classes focus on the ==problem domain==, whereas implementation classes focus on the concrete ==program code== that realizes the design.
<!--SR:!2025-12-30,1,178!2026-01-02,4,194-->
