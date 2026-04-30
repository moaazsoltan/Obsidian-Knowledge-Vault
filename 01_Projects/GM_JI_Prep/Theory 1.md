---
tags:
aliases: 8faca305-0aa8-4aa1-b651-ef58dd4365ae
created: 2025-08-09 06:11:10
modified: 2026-02-09 14:21:15
visit-later: true
parent:
---
# Theory

## Software Architecture
### Hexagonal Architecture
Hexagonal architecture prioritises business logic at its core. 
## Hexagonal Ports & Adaptors

### Why
Because software requirements change, but your business rules should not need to be rewritten just because:
- you switch from SQL Server to PostgreSQL,
- or from a web API to a message queue,
- or from a web UI to a CLI.

### **The Layers**

Think of it like an onion turned into a hexagon:

1. **Core domain**
    - Pure business logic.
    - Knows _nothing_ about the outside world.
    - Works entirely in terms of abstract interfaces.
2. **Ports** (interfaces)
    - Define _what_ the core needs from the outside world (inbound and outbound).
    - Examples: `IBookRepository`, `IPaymentGateway`.        
3. **Adapters** (implementations)
    - Actual code that talks to external systems.
    - Examples: `SqlBookRepository`, `StripePaymentGateway`, `ConsoleUI`.
    - Plug into ports.

### Dependency Injection
> Where does dependency injection come into the picture?
### **Inbound vs Outbound Ports**
- **Inbound ports**: Define what the _outside_ can do _to_ your app. (e.g., `ICommandHandler`, `IBookService`).
- **Outbound ports**: Define what your app needs _from_ the outside. (e.g., `IBookRepository`).
### **Why employers like it**

If you know Hexagonal Architecture (or similar, like **Clean Architecture**, **Onion Architecture**):
- You can design software that’s testable without a database or network.
- You can swap implementations with minimal code changes.
- You avoid tightly coupling your business logic to infrastructure.

![[Obsidian_Management/attachments/Pasted image 20250809061422.png|750]]

## Relational Database Cheat Sheet (MySQL & PostgreSQL)
---
### 1. Relational Model
- **Tables**: Store rows (records) with columns (fields).
- **Primary Key**: Uniquely identifies each row.
- **Foreign Key**: References a primary key in another table → enforces relationships.
- **Relations**:  
  - One-to-one  
  - One-to-many  
  - Many-to-many (via join table)

**Deeper Explanation**  
Relational databases are based on **E.F. Codd’s relational model**. All data is in tables, and relationships are defined by keys rather than pointers.  
This enforces **referential integrity** — no “orphan” references.  
Many-to-many relations are implemented using a table that holds two foreign keys linking two other tables.

---

### 2. ACID Properties
- **Atomicity**: All parts of a transaction succeed, or none do.
- **Consistency**: Data is always valid according to rules/constraints.
- **Isolation**: Transactions can’t see each other’s partial changes.
- **Durability**: Once committed, data is stored permanently.

**Deeper Explanation**  
ACID ensures reliability. For example, in a $100 transfer between two accounts:  
- **Atomicity** → either both debit & credit happen, or neither.  
- **Consistency** → no invalid data states allowed.  
- **Isolation** → two transactions won’t interfere mid-process.  
- **Durability** → committed transactions survive crashes.

---

### 3. Normalization
- **1NF**: No repeating groups, atomic columns only.
- **2NF**: 1NF + all non-key columns depend on the whole primary key.
- **3NF**: 2NF + no transitive dependencies (non-key depends on another non-key).

**Deeper Explanation**  
Prevents **redundancy** and **update anomalies**.  
Example: Instead of storing an author name in every book row, store it in an `authors` table and reference it via a foreign key.

```scss
Orders(OrderID, CustomerID, OrderDate)
OrderLines(OrderID, ProductID, Qty, UnitPrice)
Customers(CustomerID, CustomerName, TierID, PostalCode)
Products(ProductID, ProductName, ListPrice)
Tiers(TierID, TierName, TierDiscountPercent)
PostalCodes(PostalCode, City, Province)
OrderTags(OrderID, Tag)
```

---

### 4. Indexes
- Speed up lookups at the cost of extra storage and slower writes.
- **Types**:
  - **B-Tree**: default, good for equality and range.
  - **Hash**: fast equality lookups, no range queries.
  - **Full-text**: text searching.
  - **GIN / GiST**: PostgreSQL-specific (arrays, JSONB, etc.).

**Deeper Explanation**  
Indexes are like a book’s table of contents.  
They avoid scanning the whole table for every query.  
PostgreSQL’s **GIN** indexes are very efficient for JSONB fields and array data.

---

### 5. Transactions & Isolation Levels
- **READ UNCOMMITTED**: Allows dirty reads.
- **READ COMMITTED**: Only committed rows visible (PostgreSQL default).
- **REPEATABLE READ**: Same result if you run the same query twice in a transaction.
- **SERIALIZABLE**: Transactions behave as if executed sequentially.

**Deeper Explanation**  
Isolation levels balance performance vs correctness.  
In PostgreSQL, **MVCC** (Multi-Version Concurrency Control) allows high isolation without blocking reads.

---

### 6. Constraints
- **PRIMARY KEY**: Uniquely identifies a row.
- **FOREIGN KEY**: Validates references between tables.
- **UNIQUE**: No duplicate values allowed.
- **CHECK**: Ensures a custom rule is met.
- **NOT NULL**: Disallows empty values.

**Deeper Explanation**  
Constraints enforce data quality even if application code fails.  
Example: `CHECK (pages > 0)` prevents nonsensical values.

---

### 7. Joins
- **INNER JOIN**: Matching rows only.
- **LEFT JOIN**: All from left table + matches from right.
- **RIGHT JOIN**: All from right table + matches from left.
- **FULL OUTER JOIN**: All rows from both tables.
- **CROSS JOIN**: Cartesian product.

**Deeper Explanation**  
Joins combine normalized tables.  
Indexes on join keys speed up these operations significantly.

---

### 8. Practical SQL Examples
```sql
CREATE TABLE books (
    id SERIAL PRIMARY KEY,
    title TEXT NOT NULL,
    author TEXT NOT NULL,
    pages INT CHECK (pages > 0)
);

INSERT INTO books (title, author, pages)
VALUES ('1984', 'George Orwell', 328);

SELECT title, author FROM books WHERE pages > 300;

UPDATE books SET pages = 330 WHERE id = 1;

DELETE FROM books WHERE id = 1;

```

___
## ASP.NET Overview in the .NET + C# Ecosystem

---

### 1. .NET at the Top
- **.NET** is the overall platform — a runtime (CLR), libraries, and tools for building apps.
- You can use it to make:
  - Console apps
  - Desktop apps (WinForms, WPF, MAUI)
  - Services (Windows services, background jobs)
  - Web apps & APIs (**ASP.NET**)

---

### 2. ASP.NET as the Web Part
- ASP.NET is the **.NET framework for building web applications and APIs**.
- Built on top of **.NET** and uses **C# (or other .NET languages)**.
- Handles:
  - HTTP requests & responses
  - Routing URLs to your code
  - Model binding, validation
  - Authentication/Authorization
  - Middleware (custom request/response handling)
- Runs on **Kestrel**, the cross-platform web server in .NET Core/5/6/7/8.

---

### 3. Two Main Flavors Today
- **ASP.NET Core** — modern, cross-platform, open-source.  
  *(Most common for new projects.)*
- **ASP.NET Framework** — older, Windows-only.  
  *(Still used in many legacy applications.)*

---

### 4. Where It Sits
Think of it like this:

C# language  
↓  
.NET runtime + base libraries  
↓  
ASP.NET (specialized libraries & frameworks for web apps/APIs)  
↓  
Your application code (controllers, Razor pages, Blazor components, etc.)

---
**In short:**  
ASP.NET is not separate from .NET — it’s a **web-specific framework** inside the .NET world, and it’s what you use when you need to make a website, API, or web service using C#.

## Clean Code Principles 1
### Meaningful Names
- **Be descriptive & specific** – Names should tell you *what* something is or does.
- Avoid abbreviations unless universally understood.
- Use consistent naming conventions (e.g., verbs for functions, nouns for classes).

### Functions
- **Small and focused** – Do *one thing* and do it well.
- **Readable signature** – Keep parameters to a minimum (ideally ≤ 3).
- **No side effects** – A function should not unexpectedly change external state.
- Use **clear, descriptive names** for actions.

### Comments
- **Only when necessary** – Good code explains itself through naming and structure.
- Use comments for **why**, not **what** (the code already shows *what* it does).
- Avoid outdated or misleading comments.

### Formatting
- Keep consistent indentation, spacing, and line length.
- Group related code together and separate different sections with blank lines.
- Use whitespace for readability, not decoration.

### Objects & Data Structures
- Hide internal implementation (encapsulation).
- Prefer small, focused classes over large, multipurpose ones.
- Data should be easy to access without exposing internal workings.

### Error Handling
- Use exceptions rather than error codes.
- Keep error handling separate from main logic.
- Don’t return `null`—use exceptions, Option/Maybe types, or safe defaults.

### DRY (Don’t Repeat Yourself)
- Eliminate duplicate code—extract common logic into a single place.
- Reuse components and abstractions instead of copy-pasting.

### SOLID Principles
1. **S**ingle Responsibility – One reason to change.
2. **O**pen/Closed – Open for extension, closed for modification.
3. **L**iskov Substitution – Subclasses should work anywhere their parent works.
4. **I**nterface Segregation – No “fat” interfaces; split into smaller ones.
5. **D**ependency Inversion – Depend on abstractions, not concrete classes.

### Code Smell Awareness
- Long functions → break them down.
- Large classes → split responsibilities.
- Repeated conditionals → use polymorphism or lookup tables.

### Readability Over Cleverness
- Write code for humans first, compilers second.
- Avoid overcomplicated optimizations unless truly necessary.

___

## Clean Code Principles 2
Code is clean if it can be understood easily – by everyone on the team. Clean code can be read and enhanced by a developer other than its original author. With understandability comes readability, changeability, extensibility and maintainability.

### General rules
1. Follow standard conventions.
2. Keep it simple stupid. Simpler is always better. Reduce complexity as much as possible.
3. Boy scout rule. Leave the campground cleaner than you found it.
4. Always find root cause. Always look for the root cause of a problem.

### Design rules
1. Keep configurable data at high levels.
2. Prefer polymorphism to if/else or switch/case.
3. Separate multi-threading code.
4. Prevent over-configurability.
5. Use dependency injection.
6. Follow Law of Demeter. A class should know only its direct dependencies.

### Understandability tips
1. Be consistent. If you do something a certain way, do all similar things in the same way.
2. Use explanatory variables.
3. Encapsulate boundary conditions. Boundary conditions are hard to keep track of. Put the processing for them in one place.
4. Prefer dedicated value objects to primitive type.
5. Avoid logical dependency. Don't write methods which works correctly depending on something else in the same class.
6. Avoid negative conditionals.

### Names rules
1. Choose descriptive and unambiguous names.
2. Make meaningful distinction.
3. Use pronounceable names.
4. Use searchable names.
5. Replace magic numbers with named constants.
6. Avoid encodings. Don't append prefixes or type information.

### Functions rules
1. Small.
2. Do one thing.
3. Use descriptive names.
4. Prefer fewer arguments.
5. Have no side effects.
6. Don't use flag arguments. Split method into several independent methods that can be called from the client without the flag.

### Comments rules
1. Always try to explain yourself in code.
2. Don't be redundant.
3. Don't add obvious noise.
4. Don't use closing brace comments.
5. Don't comment out code. Just remove.
6. Use as explanation of intent.
7. Use as clarification of code.
8. Use as warning of consequences.

### Source code structure
1. Separate concepts vertically.
2. Related code should appear vertically dense.
3. Declare variables close to their usage.
4. Dependent functions should be close.
5. Similar functions should be close.
6. Place functions in the downward direction.
7. Keep lines short.
8. Don't use horizontal alignment.
9. Use white space to associate related things and disassociate weakly related.
10. Don't break indentation.

### Objects and data structures
1. Hide internal structure.
2. Prefer data structures.
3. Avoid hybrids structures (half object and half data).
4. Should be small.
5. Do one thing.
6. Small number of instance variables.
7. Base class should know nothing about their derivatives.
8. Better to have many functions than to pass some code into a function to select a behavior.
9. Prefer non-static methods to static methods.

### Tests
1. One assert per test.
2. Readable.
3. Fast.
4. Independent.
5. Repeatable.

### Code smells
1. Rigidity. The software is difficult to change. A small change causes a cascade of subsequent changes.
2. Fragility. The software breaks in many places due to a single change.
3. Immobility. You cannot reuse parts of the code in other projects because of involved risks and high effort.
4. Needless Complexity.
5. Needless Repetition.
6. Opacity. The code is hard to understand.