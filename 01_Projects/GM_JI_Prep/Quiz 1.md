---
tags:
aliases: c62ce695-a0e8-437f-a06c-69c768805294
created: 2025-08-12 00:30:16
modified: 2025-08-12 00:30:16
visit-later: true
parent:
---
Awesome—here’s a tight, mixed-format quiz built straight from your notes. Use it for a timed drill (30–40 min). Answer key’s at the end.

# Hexagonal (Ports & Adapters)

**1) MCQ:** Which layer “knows nothing about the outside world”?  
A) Adapters  
B) Ports  
C) Core domain  
D) UI

**2) MCQ:** Which statement best describes a _port_?  
A) Concrete class that talks to Stripe  
B) Interface that defines what the core needs or exposes  
C) Data mapper for SQL  
D) CLI parser

**3) True/False:** Adapters implement ports.  
**4) Short:** Give one example of an **inbound** port and one of an **outbound** port from the notes.  
**5) MCQ:** Why do employers like hexagonal/Clean/Onion?  
A) Easier to tightly couple DB to domain  
B) Business logic is testable without infra  
C) It forbids DI  
D) It requires Windows-only hosting

**6) Short:** In one sentence, state **why** we use hexagonal.  
**7) MCQ:** Swapping SQL Server → PostgreSQL without touching business rules mainly works because…  
A) Adapters plug into ports  
B) Controllers inherit from Core  
C) The core writes SQL directly  
D) ORM hides everything

**8) Short:** Where does **Dependency Injection** fit in hexagonal architecture?  
**9) True/False:** The core domain should depend on concrete classes for faster development.  
**10) Short (2–3 lines):** Define “inbound vs outbound ports” in your own words.

# Relational DBs (MySQL & PostgreSQL)

**11) MCQ:** A **foreign key** enforces…  
A) Durability  
B) Referential integrity  
C) Index coverage  
D) Serialization

**12) Short:** How are many-to-many relations typically modeled?  
**13) Match the ACID term to the idea:**  
A) Atomicity  
B) Consistency  
C) Isolation  
D) Durability

1. Survives crashes once committed
    
2. All or nothing
    
3. Valid according to rules/constraints
    
4. No seeing partial changes  
    (Answer format: A-?, B-?, C-?, D-?)
    

**14) MCQ:** PostgreSQL’s default isolation level is…  
A) READ UNCOMMITTED  
B) READ COMMITTED  
C) REPEATABLE READ  
D) SERIALIZABLE

**15) Short:** What does MVCC buy you in Postgres? (1 line)  
**16) MCQ:** Which index type is best for JSONB/arrays in Postgres?  
A) B-Tree  
B) Hash  
C) GIN  
D) Full-text

**17) True/False:** Indexes speed reads but can slow writes.  
**18) MCQ:** Which normal form removes transitive dependencies?  
A) 1NF  
B) 2NF  
C) 3NF  
D) BCNF

**19) Short:** Name **two** table-level constraints other than PK/FK.  
**20) Short (SQL):** Using the `books(id, title, author, pages)` table from your notes, write a query to list `title` and `author` for books with more than 300 pages, ordered by pages descending.

# ASP.NET in the .NET + C# Ecosystem

**21) MCQ:** ASP.NET is…  
A) A language separate from .NET  
B) The web framework inside .NET  
C) A database engine  
D) A package manager

**22) True/False:** ASP.NET Core runs cross-platform on Kestrel.  
**23) MCQ:** Which is _modern and cross-platform_ for new projects?  
A) ASP.NET Framework  
B) ASP.NET Core  
C) WPF  
D) WinForms

**24) Short:** Name three responsibilities ASP.NET handles for web apps/APIs.  
**25) Short:** Place these layers in order (top→bottom): Your app code, C# language, ASP.NET, .NET runtime.  
**26) Short:** Give two examples of what you can build in .NET (outside of ASP.NET).

# Clean Code (1 & 2)

**27) MCQ:** Best rule for function size/scope?  
A) Big, multipurpose functions  
B) Small, do one thing well  
C) Maximize parameters  
D) Prefer side effects for speed

**28) True/False:** Comments should mainly explain _why_, not _what_.  
**29) MCQ:** Which SOLID principle says “depend on abstractions, not concretions”?  
A) SRP  
B) OCP  
C) LSP  
D) DIP

**30) Short:** Give two smells that suggest refactoring.  
**31) Short:** DRY in one sentence.  
**32) MCQ:** Which is **not** a constraint type from your notes?  
A) UNIQUE  
B) CHECK  
C) NOT NULL  
D) PARTITION

**33) Short:** Two naming rules you’ll follow tomorrow in code review.  
**34) True/False:** Prefer dedicated value objects to primitive types.  
**35) Short:** “Don’t use flag arguments” — what should you do instead?  
**36) Short:** One test rule that keeps a suite healthy.

---

## Answer Key

1. C
    
2. B
    
3. True
    
4. Inbound e.g. `IBookService`/`ICommandHandler`; Outbound e.g. `IBookRepository`.
    
5. B
    
6. Because requirements change; ports/adapters let you swap tech without rewriting business rules.
    
7. A
    
8. DI wires concrete **adapters** into **ports** at composition/startup (often via constructor injection), keeping the core on abstractions.
    
9. False
    
10. Inbound: what the outside can invoke on the app; Outbound: what the app requires from outside systems.
    
11. B
    
12. With a join table holding two FKs to the related tables.
    
13. A-2, B-3, C-4, D-1
    
14. B
    
15. High isolation with non-blocking reads (multiple versions instead of locking).
    
16. C (GIN)
    
17. True
    
18. C (3NF)
    
19. UNIQUE, CHECK, NOT NULL (any two).
    

```sql
SELECT title, author
FROM books
WHERE pages > 300
ORDER BY pages DESC;
```

21. B
    
22. True
    
23. B
    
24. Any three: routing, HTTP handling, model binding, validation, authN/authZ, middleware.
    
25. C# → .NET runtime → ASP.NET → Your app code.
    
26. Examples: console apps, desktop (WPF/WinForms/MAUI), services/background jobs.
    
27. B
    
28. True
    
29. D (Dependency Inversion Principle)
    
30. Any two: rigidity, fragility, immobility, needless complexity/repetition, opacity.
    
31. Remove duplication; keep a single source of truth.
    
32. D (PARTITION isn’t listed as a constraint in your sheet)
    
33. E.g., use pronounceable, searchable names; verbs for functions, nouns for classes; avoid abbreviations.
    
34. True
    
35. Split into separate focused methods/APIs instead of toggling behavior with a flag.
    
36. E.g., tests should be fast, independent, repeatable, readable; aim for one assert per test.
    

If you want, I can turn this into an Obsidian-ready file (H2 top level) or spin up a second “challenge” set with scenario questions only.

___
## Corrections
Nice work, Byte. Here’s a quick check + fixes so you can tighten things up fast.

# Snapshot

You nailed 13–15 / 36 (a few partials). Strong on the hexagonal basics + SOLID; gaps are DB fundamentals (ACID/isolation/indexes), ASP.NET layering, and a few clean-code details. Here are precise corrections:

# Hexagonal (Ports & Adapters)

- **Q1** Core domain is the layer that knows nothing about the outside world.
    
- **Q4** Needed examples: **Inbound**: `IBookService` or `ICommandHandler`. **Outbound**: `IBookRepository`.
    
- **Q8** DI = how you **wire adapters to ports** at composition time (e.g., `services.AddScoped<IBookRepository, SqlBookRepository>();`). The core depends on interfaces, not “classes inheriting from interfaces.”
    

# Relational DBs

- **Q12** Many-to-many = a **join table** with two FKs (e.g., `book_id`, `author_id`).
    
- **Q13** Mapping: A-2, B-3, C-4, D-1.
    
- **Q14** PostgreSQL default isolation: **READ COMMITTED**.
    
- **Q15** MVCC ⇒ readers see a **snapshot**; high concurrency, **non-blocking reads**.
    
- **Q16** JSONB/arrays: **GIN** index.
    
- **Q17** True: indexes **speed reads, slow writes** a bit.
    
- **Q18** Transitive deps removed by **3NF**.
    
- **Q19** Examples: **UNIQUE**, **CHECK**, **NOT NULL**.
    
- **Q20** Missing filter:
    
    ```sql
    SELECT title, author
    FROM books
    WHERE pages > 300
    ORDER BY pages DESC;
    ```
    

# ASP.NET / .NET

- **Q21** ASP.NET is the **web framework inside .NET** (B).
    
- **Q24** Responsibilities (pick any 3): **routing**, **HTTP handling**, **model binding**, **validation**, **authN/authZ**, **middleware**.
    
- **Q25** Order (top→bottom): **C# language → .NET runtime → ASP.NET → Your app code**.
    
- **Q26** Non-web things you can build: **console apps**, **desktop (WPF/WinForms/MAUI)**, **Windows services/background jobs**.
    

# Clean Code

- **Q32** Not a listed constraint: **PARTITION** (correct is D).
    
- **Q33** Go with: **pronounceable, searchable, descriptive names**; **verbs for functions, nouns for classes**; **replace magic numbers**.
    
- **Q34** True: **prefer value objects** to primitives.
    
- **Q35** Don’t use flag args → **split into separate, focused methods/APIs**.
    
- **Q36** Healthy tests: **fast, independent, repeatable**; aim for **one assert per test**.
    

---

Want me to spin a **Round 2 quiz** focused only on your weak spots (ACID/isolation, indexes, ASP.NET layering) or package this as an **Obsidian** note for cram-friendly review?