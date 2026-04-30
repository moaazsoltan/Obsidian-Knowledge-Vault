---
tags:
aliases: b5f0c8fe-75bd-4b74-8730-98a44be5b356
created: 2025-11-15 16:06:59
modified: 2026-02-09 14:21:14
visit-later: true
parent:
---
# GRASP DESIGN
## The Micro Development Process (by Grady Booch)

> The following steps start with analysis and continue with design
### 1. Identify Elements
Problem domain abstraction are discovered, differentiate which items are of interest and which are not.
Product: Dictionary[^1] consisting of all significant classes and objects using meaningful names that imply their semantics. Dictionary expands as development proceeds.
### 2. Defining Element Collaboration and Responsibilities
- Describe how elements work together to  achieve behavioural requirements.
- Element refine is achieved through distribution of responsibilities
- **Assignment of responsibilities, separation of concerns**
### 3. Defining Element Relationships
- Association between classes and objects including inheritance and aggregations relationships are specified/established
- Defining element relationships establishes the initial form of the solution
responsibilities
### 4. Detailing Element Semantics
- Detailed internal structure of element
- semantics: responsibilities, elements: classes and objects.
## Macro Development
- Requirements
- Analysis & Design
- Implementation
- Test
- Deployment

> OOA/D Focuses on Micro development, primarily
## Steps of Design

1. Identify responsibilities from use cases (and operation contracts).  
2. Search for appropriate classes for assigning the responsibilities.  
   - First, search in the set of previously designed software classes.  
   - If there is no proper software class, search in the domain model.  
   - Take a conceptual class from the domain model (real world), create a software class with the same name, and assign responsibility to this class.  
3. Use design principles and patterns to make your decisions.  
4. Express your design using UML class diagrams and interaction (sequence, communication ) diagrams.  

### Responsibilities of objects: knowing and doing

- #### **Doing responsibilities:**  
  - doing something by itself, such as creating an object or doing a calculation  
  - initiating action in other objects  
  - controlling and coordinating activities in other objects  

- #### **Knowing the responsibilities of an object include:**  
  - knowing about **private encapsulated data**  
  - knowing about **related objects**  
  - knowing about **things it can derive or calculate**  

## Components of the design
> Diagram
![[Obsidian_Management/attachments/Pasted image 20251116005804.png|750]]

## Dieter Rams' ten principles of "good design":

- Dieter Rams (1932-) is a German industrial designer.
- His principles are not directly related to software development. However, most of them are also applicable to the world of software
### Principles:
1. Good design is **innovative**.
2. Good design makes a **product useful.**
3. Good design is **aesthetic**.
4. Good design makes a product **understandable**.
5. Good design is **unobtrusive**.
6. Good design is **honest**.
7. Good design is **long-lasting**.
8. Good design is t**horough down to the last detail**.
9. Good design is **environmentally friendly**.
10. G**ood design is as little design as possible**.

## Design Principles and Design Patterns

- **Design principles** and **software design patterns** are used as *guidelines* for making decisions at the design level.
- **Design principles** are *basic advice* about object-oriented design.
	- **For example:**  
		- "Model-view separation",  
		- "Favour composition over inheritance",  
		- "Assign responsibilities so that coupling remains low".

- A **software design pattern** is a named and well-known problem/solution pair that can be applied in new contexts.
- Patterns describe solutions discovered by experienced software developers for common problems in software design.
- Design patterns include GRASP patterns and GoF design patterns, which are widely used

## The Origin of Design Patterns:

- **Design patterns were introduced by architect Christopher Alexander[^2][^3] in the field of architecture.**
- **He asked these questions:**
  - What makes us know when an architectural design is good?
  - Can we know good design?
  - Is there an objective basis for such a judgement?

- Alexander postulates that the judgement that a building is beautiful (well designed) is not simply a matter of taste.
- He claimed that we can describe beauty on an objective basis that can be measured.
- He studied the problem: «What is present in a good quality design that is not in a poor quality design?»
- Alexander observed buildings, towns, streets, and virtually every other aspect of living spaces that humans have built for themselves.
- He discovered that, for a particular architectural creation, suitable constructs had things in common with each other.
- Structures that solve similar problems (schools, hospital buildings, streets, gardens, etc.), even though they look different, have similarities if their designs are high-quality.
- He called these similarities **patterns**.
- He defined a pattern as “a solution to a problem in a context.”
- Each **pattern** describes  
  - a **problem** that occurs **repeatedly** in our environment  
  - and then describes the **core of the solution** to that problem  
  - so that you can use this solution a million times over without ever doing it the same way twice.

The Works of Alexander have influenced the world of software development and led to the creation of software design patterns.

## Software Design Patterns

### **What:**
- Guidelines for making decisions at the design level.
- Software designers face common (similar) problems in different projects.
- Experienced designers reuse solutions that have worked in the past.
- Patterns describe solutions discovered by experienced software developers for common problems in software design.
- **A software design pattern** is a named and well-known problem/solution pair that can be applied in new contexts.

### **Why:**
- Using patterns allows designers to create flexible and reusable designs.
- Names of design patterns are also crucial as they constitute a new vocabulary **(common language)** for designers. A single word or noun phrase (e.g., controller, pure fabrication, adapter, strategy, observer, etc.) can express many information pages.

### **Which:**
- There are many software pattern sets.
-  **GRASP** and **GoF** design patterns are 2 examples


## Design with GRASP

- **GRASP** (General Responsibility Assignment Software Patterns) is a collection of some principles and basic patterns.
- This set is composed by Craig Larman[^4]  as a learning aid.
- However, these principles/patterns can also be applied to industrial software projects.
- There are 9 GRASP patterns:
  1. Controller
  2. Creator
  3. Information Expert
  4. Low Coupling
  5. High Cohesion
  6. Polymorphism
  7. Pure Fabrication
  8. Indirection
  9. Protected Variations
## GRASP: Controller

> The Controller pattern depends on the Model-View Separation Principle.  


- Model-View Separation Principle:  
	- Do not connect or couple **non-UI objects (business layer objects)** directly to **UI (user interface) objects**.  
	- Do not put application logic (such as a tax calculation) in the UI object methods.  
		- UI objects should only initialise UI elements, receive UI events (such as a mouse click on a button), and delegate requests for application logic to non-UI objects (such as domain objects).  


- The motivation for Model-View Separation includes:  
	- To allow **separate** **development** of the model and user interface layers.  
	- To **minimise** the **impact** of requirements changes in the interface upon the domain layer.  
	- It decouples data (model) from presentation (views), so multiple different views can present the same model.
	- To allow execution of the model layer independent of the user interface layer, such as in a message-processing or batch-mode system.  
	- To allow easy porting of the model layer to another user interface framework (desktop, web, mobile).

### Controller Pattern

#### **Problem:**
- What first object beyond the UI layer receives and coordinates ("controls") a system operation? (See next page)

**Solution**: (preface)
- Place a controller object between two layers.
- This object will receive messages from one layer and delegate them to a proper object in the other layer.
- Assign the responsibility to an object representing one of these choices:
  - **Facade Controller**: It represents the **overall "system," a "root object"**, a device that the software is running within, or a major subsystem (these are all variations of a facade controller).
  - **Session Controller**: Represents a use case scenario within which the system operation occurs (a use case or session controller).

![[Obsidian_Management/attachments/Pasted image 20251116011639.png|700]]
#### Solution: Controller
- The controller can be  
  - a real-world object (low representational gap) or  
  - an artificial object.  

- Note that in the domain of POS, a Register (POS Terminal) receives all system inputs from the cashier.  

An object of a Register can be the controller in our system.
![[Obsidian_Management/attachments/Pasted image 20251116013016.png|750]]
- The controller is a kind of "**facade**" on the domain layer from the UI layer.  
- ***The controller does not perform the operation; it only delegates it***.  
#### The two types of controllers

1) **Facade Controller:**  
	- All system operations are assigned to one controller.

![[Obsidian_Management/attachments/Pasted image 20251116013113.png|500]]

2) **Session Controller:**  
	- There is a separate controller for each use case.  
	- Choosing a use case controller is suitable when we have many system operations and wish to distribute responsibilities to keep each controller class lightweight and focused.

![[Obsidian_Management/attachments/Pasted image 20251116013057.png|500]]
## GRASP: Creator
- One of the first problems you will face in OO design is: Who creates object X?
- The creation of objects is one of the most common activities in an object-oriented system.
- If the responsibility is assigned well, the design can support low coupling, increased clarity, encapsulation, and re-usability.

### Creator pattern:
#### **Problem:**
Who should be responsible for creating a new instance (object) of some class?
#### **Solution:**
Assign class B the responsibility to create an instance of class A if one of these is true:
- [ ] B "contains" or compositely aggregates A. (If b is destroyed then so is A) | UML Notation B ◼─── A
- [ ] B records A.
- [ ] B closely uses A.
- [ ] B has the initialising data for A that will be passed to A when it is created.

> [!QUOTE] Title
> The Factory (GoF) pattern that provides a detailed solution to the problem of creating objects.

### Design Example: Starting a new sale, makeNewSale

#### Problem
Assume that we have written an operation contract for the makeNewSale operation.  
Actually, "make a new sale" (or "start a new sale") is a simple operation and responsibilities regarding this operation can also be defined without contracts.  

However, to familiarize ourselves with the responsibilities, we make our first designs using operation contracts.

- **Contract CO1**: makeNewSale  
- **Operation**: makeNewSale()  
- **Cross References**: Use Cases: Process Sale  
- **Preconditions**: none  
- **Postconditions**: 
	- A Sale instance s was created (instance creation).  
	  - s was associated with the Register (association formed).  
	  - Attributes of s were initialised (attribute modification).

#### Solution Approach
##### 1. Finding responsibilities:
- **Postconditions provide us with responsibilities.**  
	- Who (which object) will create the object s of class Sale?  
	- Who will associate s with Register?  
	- Who will initialize s?  
	- If we have not chosen the controller yet, we must decide "who will get the makenewSale operation and delegate it".

##### 2. Assigning responsibilities:
To assign these responsibilities, we will first search in the set of design (software) classes.
Assume that we are at the beginning of the design; therefore, there is no software class.
In this case, we will look at the domain model.

-  Controller:
	  - When we analyze our POS system, we see that all system operations are entered via the POS terminal (register).
	  - Therefore, choosing a real-world, device-object facade controller like Register is satisfactory if there are only a few system operations and the facade controller is not taking on too many responsibilities.

- Creating the Sale and associating it with the Register:
	- The Domain Model shows that a Register records a Sale;
	- Thus, Register is a reasonable candidate for creating a Sale.
	- By having the Register create the Sale, we can easily associate the Register because the Register will have a reference to the current Sale instance.

- Initialising the Sale:
	- When the Sale is created, it must create an empty collection (such as a List) to record all the future SalesLineltem instances that will be added.

##### Design as UML class and interaction diagram
![[Obsidian_Management/attachments/Pasted image 20251115225746.png|600]]

## GRASP: Information Expert
Also referred to as Expert.
### Problem:
What is the general principle of assigning responsibilities to objects?

### **Solution:**
Assign responsibility to the information expert, the class, with the information necessary to fulfill the responsibility.

- It is a fundamental guiding principle of object design.
- It expresses the common "intuition" that objects do things related to the information they have.
### Design Example:
Calculating the grand total of a sale  
From the use case "UCI Process Sale":  
5. System presents the total with taxes calculated.  
Because of the Model-View Separation principle, we are not concerned with how the sale total will be displayed (UI), but we must ensure that the total is known.  
Besides, we do not consider the calculation of taxes in this iteration.  
The responsibility:  
Who should be responsible for knowing the grand total of a sale?  

#### Solution: Who should be responsible for knowing the grand total of a sale?

Where to find software classes?  

-  First, refer to the Design Model and assign the responsibility if there is a relevant software class.  
- Otherwise, examine the Domain Model and use it to inspire the development of related design (software) classes.  
- In this example, we assume that we are just starting design work and that there is no design model or a minimal Design Model.  
- Therefore, we look directly to the Domain Model (5.21) for information experts.  
- We need to know about all the SalesLineltem instances of a sale and the sum of their subtotals.  
- As per the Domain Model (5.21), A Sale instance contains them.  
- Following the Information Expert guideline, Sale is an appropriate class for this responsibility.  

![[Obsidian_Management/attachments/Pasted image 20251115233036.png|650]]
#### Delegation of responsibilities to other classes:

- Sale cannot calculate the total by itself.
- To calculate the total, Sale needs the subtotals of SalesLineltems.
- The SalesLineltem knows its quantity and its associated ProductDescription; therefore, by Expert, SalesLineltem should determine the subtotal;
- The ProductDescription is an information expert on answering its price; therefore, SalesLineltem sends it a message asking for the product price.

**Design:** Calculating the total of the Sale

![[Obsidian_Management/attachments/Pasted image 20251115233148.png]]

## Grasp: Low Coupling
> Coupling is a measure of how strongly one element is connected to another (knowledge of or dependency on each other). Weak coupling implies lack of dependency or access to each other's attributes.

- Forms of coupling from class X to class Y :  
	- X has an attribute (reference or instance variable) of type Y.  
	- An X object calls on services (methods) of a Y object.  
	- X has a method that references an instance of Y. It means a method of X includes a parameter, local variable, or return value of type Y.  
	- X is a direct or indirect subclass of Y.  
	- Y is an interface, and X implements that interface (Java).  
- A class with high (or strong) coupling is not desirable because  
	- Changes in other classes (Y) affect the class (X),  
	- Harder to understand (X) in isolation,  
	- Harder to reuse (X) because its use requires the additional presence of the classes on which it depends (Y)  
### Low Coupling pattern:
#### Problem:
How to support low dependency, low change impact, and increased reuse?
#### Solution:
Assign a responsibility so that coupling remains low. Use this principle to evaluate alternatives.
- **Design Example**: Making the Payment, makePayment operation
	- What class should be responsible for creating a Payment instance and associating it with the Sale?
- **Solution 1 (coupling is high):**
	- Since a Register "records" a Payment in the real-world domain, the Creator (and also Expert) pattern suggests Register as a candidate for creating the Payment.
![[Obsidian_Management/attachments/Pasted image 20251115234432.png]]
- **Solution 2 (couple is lower):**  Making the payment
	- Sale creates the payment
		- With this assignment the coupling is lower then the first solution
		- There is no coupling between Register and Payment
		- According to the low coupling pattern Solution 2 is better than solution 1.
	![[Obsidian_Management/attachments/Pasted image 20251115234611.png]]

## GRASP: High Cohesion
> **Cohesion** (more specifically, **functional cohesion**) is a measure of how strongly related and focused the responsibilities of a class are.

- A class with high cohesion  
	  - has a relatively small number of methods  
	  - with highly related functionality,  
	  - and does not do too much work.  
- If the required task is large, the class should collaborate with other classes to share the effort.
- A class with low cohesion does many unrelated things or too much work. Such classes (with low cohesion) are not desirable because it is  
	  - hard to understand  
	  - hard to reuse,  
	  - hard to maintain,  
	  - affected by many changes.  

### High Cohesion pattern:
#### **Problem:**
How to keep objects focused, understandable, and manageable?
#### **Solution:**
Assign responsibilities in a way that ensures high cohesion. Use this principle to evaluate alternatives.

### Design Example 1: Making the payment, makePayment operation

We consider the same problem solved using the "Low Coupling" pattern.  
What class should be responsible for creating and associating a Payment instance with the Sale?  

#### **Solution 1:**  
Since a Register "records" a payment in the real-world domain, the Creator (and also Expert) pattern suggests the Register as a candidate for creating the Payment.

![[Obsidian_Management/attachments/Pasted image 20251116003610.png]]
In this isolated example, this assignment may be reasonable.  
However, since the Register class is a controller, it will become increasingly incohesive if we continue to make it responsible for doing most of the work related to system operations.

#### Solution 2
The single "Payment creation" task does not make the Register incohesive. However, if there are, for example, fifty system operations, all received by Register, and if Register did the work related to each, it would become a "bloated" incohesive object.
So, it must delegate some of the work.
As a result, the Sale creates the Payment.
![[Obsidian_Management/attachments/Pasted image 20251116003639.png]]

### Design Example 2: Storing a sale into a database  
Who is responsible for writing data of a Sale into the database?  
Since Sale is the information expert, we may put methods in this class to handle database operations.  
This decision violates "high cohesion" and "separation of concerns" principles.  
The Sale class is responsible for the financial operations of a sale.  
Database operations should be delegated to another class.

### **Conclusion**:  
- A real-world analogy: It is a common observation that if a person takes on too many unrelated responsibilities, especially ones that should properly be delegated to others, then this person is ineffective.  
- Like Low Coupling, High Cohesion is a principle to remember during all design decisions; it is an underlying goal to consider continually.  
- A highly cohesive class is advantageous because it is relatively easy to maintain, understand, and reuse.  
- The reusability of fine-grained, highly related functionality increases because a cohesive class can fit into various systems.  

## Design Principles so far:

- **Low Representational Gap (between real-world and software)**  
	- This is the main idea in object orientation.  
	- We take inspiration from the application (real-world) domain in creating software classes.  
	- Software classes have the same (similar) names as domain classes.  
	- Software classes have domain-familiar information and responsibilities.  
	- The aim is to improve the understandability of software.  

- **Separation of concerns:** Concerns are related to features of the software.  
	- Do not insert responsibilities about different concerns into the same class.  
	- For example, UI, data, and business models are different concerns.  
	- Calculating the total of a sale, credit card operations, and inventory operations are different concerns.  
	- The class Sale should not contain methods about UI, database, or inventory.  

- **Model-View separation:**  
	- This principle is a particular case of the "separation of concerns" principle.  
	- Do not directly connect non-UI objects (business layer objects) to UI objects.  
	- Do not put application logic (such as a tax calculation) in the UI object methods.  


## Design Principles so far:

- **Controller** (GRASP): Put a controller object between two layers.
- **Creator** (GRASP): The answer to "Who creates the object X ?".
- **Information expert** (GRASP): Assign responsibility to the class with the information necessary to fulfill the responsibility.
- **Low Coupling** (GRASP): Assign responsibilities in a way that keeps coupling low.
- **High cohesion** (GRASP): A class with high cohesion has a relatively small number of methods with highly related functionality and does not do too much work.
- **Modular Design**: Modularity is the property of a system that has been decomposed into a set of cohesive and loosely coupled modules.

___
[^1]:Not to be confused with Glossary(Key Domain Terminology and Data dictionary) and Category list (Define conceptual classes in your application domain using the list containing many common categories). Data Dictionary records requirements related to data such as validation.
[^2]: Alexander, C., Ishikawa, S., Silverstein, M., A Pattern Language: Towns, Buildings, Construction, Oxford University Press, 1977.  
[^3]: Alexander, C., The Timeless Way of Building, Oxford University Press, 1979.
[^4]:Craig Larman, Applying UML and Patterns , An Introduction to OOA/D and Iterative Development, 3/e, 2005