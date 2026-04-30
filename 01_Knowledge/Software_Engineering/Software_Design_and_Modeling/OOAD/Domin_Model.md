---
tags:
aliases: 7494cc69-43f3-438f-b0d9-187330fe2e0d
created: 2025-10-21 19:52:24
modified: 2026-02-09 14:21:14
visit-later: true
parent:
---
# Domain Model

- Domain model is a conceptual model of the real world problem domain, not the software implementation where UML class diagrams are used to present the domain models.
- Real-situation conceptual classes, not software classes
- Real world concepts are OK for domain model
- Software artifacts are not a part of domain model. They can be included in the design model.
### Domain model anatomy
A domain model presents three items:
- Domain objects or conceptual classes
- Associations between conceptual classes
- Attributes of conceptual classes.

Reference: [Class Contextual Terminology](01_Knowledge/Software_Engineering/Software_Design_and_Modeling/OOAD/Class_Contextual_Terminology.md)
biPad
### Benefits of a domain model:
- Help understand the (real-world) system.
- Acts as a source when we define software classes at the design level.
- To better understand the problem domain analysis and subsequent domain model development is necessary

## Lower representational gap between real-world and software system
> Names and responsibilities of software classes at the design level are inspired by the conceptual classes in the domain model

The domain (analysis) model and software (design) model will not always be the same but they will be similar (low representational gap).

## Example
This is a partial domain model for a POS(point of sale) system

## Creating a Domain Models
- Find conceptual Classes
- Add associations and attributes
- Draw them as classes in a UML class diagram


## Finding Conceptual Classes
> There are three strategies to finding conceptual classes

- Reuse or Modify existing models
	- There are published domain models for many common domains such as inventory, health, finance etc
- Use **Category list**. Define conceptual classes in your application domain using the list containing many common categories
- Identify **noun phrases** in the use cases.
 

### Finding Conceptual Classes using Noune Phrase Identification
> Identify the nouns and noun phrases in textual description of a domain (use cases) and consider them as candidate conceptual classes or attributes

___
Main Success Scenario (or Basic Flow):
1. **Customer arrives at a **POS checkout** with **goods** and/or services to purchase.
2. The **cashier** starts a new **sale**.****
3. The **cashier** enters the **item identifier.**
4. System records **sale line item** and presents **item description**,  **price**, and **running total**. Price is calculated from a set of price rules.
The cashier repeats steps 3-4 until indicates done.
5. The system presents the total with **taxes** calculated.
6. The cashier tells the Customer the total and asks for **payment**.
7. Customer pays, and the System handles payment.
8. The system logs the completed sale and sends sale and payment information to the external **Accounting** system (for accounting and **commissions**) and **Inventory** system (to update inventory).
9. System presents **receipt**.
10. Customer leaves with receipt and goods (if any).
Extensions:
7a. Paying by cash:
11. Cashier enters the cash **amount tendered**.
12. The system presents the **balance due**.
___
### Eliminating Unnecessary noun phrases
> Not all noun phrases in a use case represent conceptual classes.

- The Following Noun Phrases should be eliminated
	- Different noun phrases representing the same concept rendering one of them redundant. Choose the more descriptive
	- Some conceptual classes aren't relevant to the system scope and are therefore ignored
	- Some noun phrases may refer to attributes. Attributes should be primitive data types such as numbers and text
- This method can be combined with [[Domain_Model#Finding Conceptual Classes|category list]].

### The Mapmaker Approach
> A domain model can be thought of as a map of concepts or things in an application domain. Therefore we can make a domain model in the spirit that a cartographer or mapmaker works!

- Use Existing names in the the territory
	- Mapmakers do not change the name of cities on a map
	- Use vocab of the domain for conceptual classes and attributes
- Exclude irrelevant features
	- on a map that'd be borders of cities
	- Exclude classes or attributes without any noteworthy role
- Don't add things that aren't there
	- Map maker doesn't show things that aren't there
	- Exclude things that are not int he problem domain under consideration

## Description (Specification) Classes

These classes exist to contain data that should exist beyond ephemeral classes. They are classes that would exist in domain model even though they aren't mentioned in use cases.

## Associations
> Relationships between classes that indicate meaningful connections

- Association are not a function call between software classes
- Associations in the domain  model are mostly bidirectional
- Example: Register records current sale. Current sale is record by register. 
	- ![[Obsidian_Management/attachments/Pasted image 20251114235858.png|350]]
	

## Multiplicity
> Multiplicity refers to how many instances of class A can be associated simultaneously at a particular moment with one instance of class B.

### Example
![[Obsidian_Management/attachments/Pasted image 20251115003827.png|500]]
> Left to the right: One student takes at least one or more courses.
> Right to the left: One course is taken at least by five or more students.
> Multiplicity numbers are obtained from the requirements of the stakeholders.

#### Additional notations
![[Obsidian_Management/attachments/Pasted image 20251115003952.png|550]]

## Finding Associations
- Associations can be found by finding verbs in use cases
- by using the "common associations" list
### Example


## Attributes
- Identify attributes of conceptual classes (real-world attributes, not software data).
- Include attributes that the requirements suggest or imply a need to remember information (IDs, Registration numbers, date / time of sale)
- Attributes should be primitive data types (Numbers, characters, string, boolean)
- The type generally shouldn't be a complex domain concept
> [!caution]
> If a concept has properties and behaviour, it is no longer an attribute but a separate conceptual class

## Operation Contracts
- While use cases and domains models are general sufficient to understand requirements more complex systems require mor precise descriptions of system behaviour. 
- Operations contracts supplement use cases
- An Operation contract is written for each complex operation in the use case to describe it in detail.
	- Example of operations:
		- Make a new Sale
		- Enter Item ID
		- End sale
- An operation contract describes  the changes in the state of objects in the domain model when the related operations have completed. i.e what happened to the system during execution of the related operation
- Operations contracts are another way to identify system's responsibility
### Operation Contract Format
> We are primarily looking to answer "what" not "how".  Post conditions elaborate responsibilities that must be assigned to objects in the design stage

| Contract number & name |                                                                                                         |
| ---------------------- | ------------------------------------------------------------------------------------------------------- |
| Operation              | Name and parameters (signatures)                                                                        |
| Reference              | The related use case                                                                                    |
| Preconditions          | What must be true to run this operation                                                                 |
| Postconditions         | Changes in the state of objects in the domain model post execution (instance, attributes, associations) |

## Writing post-conditions

- Post conditions aren't actions but observations of the domain model objects that are true when an operation has finished
- **What** (not how) are the changes of state of real world objects int he system after the operation?
- Post conditions should be written in past tense
> An analogy is take a picture of the stage before the operation, close the curtains while the operations i carried out then open the curtains and take a second picture. Comapre before and after pictures and express as post conditions in the changes in state.
