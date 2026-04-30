---
tags:
aliases: bffc1b11-844d-41b7-8e35-5a49aee12b60
created: 2025-10-03 10:07:21
modified: 2026-02-09 14:21:14
visit-later: true
parent:
---
# `= this.file.name`
OODA stands for object oriented Analysis & Design.
![[Obsidian_Management/attachments/Pasted image 20251006141251.png|500]]
## Analysis VS Design
Analysis emphasises investigation of the problems and requirements. Design emphasis a conceptual solution that fulfils requirements rather than actual **implementation**. 
Example: description of database schema and software objects is Design, whereas analysis is broader questions about function

> *Do the right thing (analysis), and do the thing right (design)*

### Analysis
Analysis emphasises an investigation of the problem and requirements, rather than a solution. "Analysis" is a broad term, best qualified, as in requirements analysis (an investigation of the requirements) or object analysis (an investigation of the domain objects).
### Design 
Design emphasises a conceptual solution that fulfils the requirements, rather than its implementation. For example, a description of a database schema and software objects. Ultimately, designs can be implemented.
## Object-Oriented Analysis
Analysis done in order to find the describe objects or concepts in the problem domain. The purpose of OO analysis is to identify the objects of a system that need to be designed.

During OOA, the goal is to identify the objects, their attributes, behaviours, and relationships, without focusing on how the system will be implemented.

## Object-Oriented Design
Emphasis on defining software object and how they collaborate to fulfil requirements. OOD involves specifying how data attributes are organized within the objects. This includes determining the types of data each object will hold and how they relate to one another.

![[Obsidian_Management/attachments/Pasted image 20251004172432.png|750]]
### Procedural Description of Operations
OOD requires a procedural description for each operation that an object can perform. This involves detailing the steps or processes involved in carrying out specific tasks

![[Obsidian_Management/attachments/Pasted image 20251006142917.png|650]]
## High-level Process Example of Analysis and Design

### Analysis
#### Requirements Analysis
This would include Use Cases  which are comprised of stories and/or scenarios of how people use application. Use cases are not OO artifacts.

#### Define Domain Model
Description of the domain from the perspective of objects. This is still non-technical. Its essentially conceptual. IT is called **[[Conceptual Object Model]]**

#### Define Interaction Diagrams
~~Assign object responsibility (attribute and methods)~~ and draw interaction diagrams (how different objects interact with each other if at all). This can be down using a **[[sequence diagram]]**.
![[Obsidian_Management/attachments/Pasted image 20251004173824.png|500]]
> Software object designs and programs take inspiration from real-world domains but are not a direct model or simulation of the real world
### Define design class diagrams
Attributes and class methods. Unlike the showing real-world classes this shows software classes.
![[Obsidian_Management/attachments/Pasted image 20251004174506.png|500]]
 
## Example
![[Obsidian_Management/attachments/Pasted image 20251006144015.png|800]]