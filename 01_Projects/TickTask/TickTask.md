---
tags:
aliases:
created: 2026-01-18 20:22:29
modified: 2026-01-19 13:17:45
visit-later: true
parent:
uid:
---
## Use Cases

## UC1
- Run Program from command line
- Add a Task (name, due date / time, deadline Date and time)
- See Current Tasks

## UC2
- Run Program from command line
- Ask to see current tasks
- Complete a ask

## UC3
- See tasks
- Edit a task

## Domain Objects
Task
Task Manager

## Class Diagram
```mermaid
classDiagram
    class TaskManager {
        -List~TaskItem~ _tasks
        -int _nextId
        +IReadOnlyList~TaskItem~ GetAll()
        +TaskItem Add(string name, DateTime? dueAt, DateTime? deadlineAt, Priority priority)
        +void Complete(int id)
        +void Edit(int id, string? name, DateTime? dueAt, DateTime? deadlineAt, Priority? priority)
        +void Remove(int id)
    }

    class TaskItem {
        +int Id
        +string Name
        +Priority Priority
        +DateTime? DueAt
        +DateTime? DeadlineAt
        +bool IsCompleted
        +DateTime? CompletedAt
        +void MarkComplete()
        +void Rename(string name)
        +void SetDue(DateTime? dueAt)
        +void SetDeadline(DateTime? deadlineAt)
        +void SetPriority(Priority priority)
    }

    class Priority {
      <<enumeration>>
      Low
      Medium
      High
    }

    TaskManager "1" o-- "0..*" TaskItem

```

## Learned Concepts
- **DTO**: A **Data Transfer Object** is a class designed **only** to hold data. It has no behaviour, no rules, and no logic. It is just a container.
	- Work well with Serialisation
- **Reflection**: Reflection is like a "Master Key" or an "Inspector" for your code. It is a special feature in C# that allows a program to look at **itself** while it is running.
	- **Without Reflection:** Code A tries to access a private variable in Code B. The compiler stops it: _"Access Denied."_
	- **With Reflection:** A library (like `System.Text.Json`) says: _"I don't care about your rules. I am going to inspect this class, find the variable named 'Id', and force a value into it."_
	- **Why do we use it?** 
		- It allows generic libraries (like JSON savers) to work with **any** class you write, without you having to write specific code for every single variable.
- "**Rehydration**" is a metaphor used often in programming (also called "Deserialization").
	- **Dehydrating (Saving):** Think of a fresh grape (your live Object). To store it for a long time, you dry it out into a raisin (JSON text). It’s smaller, easy to transport, but it doesn't "work" like a grape anymore.
	- **Rehydrating (Loading):** You take that raisin (JSON) and put water back into it to turn it back into a grape (Live Object).
- **Dependency inject**:
	- An alternative approach to singletons and automating managing dependencies between different classes.
	- - **Singleton (`.AddSingleton`):** The Robot creates the object **once** the very first time it is requested. It puts a label on it and keeps it on a shelf. Every time _anyone_ asks for that service effectively, the Robot grabs that exact same object off the shelf and hands it over.
	    - **Analogy:** A shared whiteboard on the wall. Everyone writes on the same board.
	- **Transient (`.AddTransient`):** The Robot creates a **brand new** object every single time it is requested. It hands you the new one and immediately forgets about it. It never reuses them.
		- **Analogy:** A pad of sticky notes. Every time someone asks for paper, they get a fresh, blank sheet.

## Code Snippets
### Singleton Approach
```cs
// Single thread creation imperative
private static readonly Lazy<TaskManager> _singleton =
    new Lazy<TaskManager>(() => new TaskManager());
private static TaskManager Instance => _singleton.Value;
private readonly bool _isInitialized = false;

```

### Dependency Injection Approach (Singletone)
```cs
	//-----------------------
	// --- DI SETUP START ---
	//-----------------------
	
	// 1. Create the builder (The "Menu")
	var serviceCollection = new ServiceCollection();

	// 2. Register TaskManager as a Singleton
	// This tells the container: "Whenever someone asks for TaskManager, give them the SAME instance."
	serviceCollection.AddSingleton<TaskManager>();

	// 3. Build the container (The "Robot")
	var serviceProvider = serviceCollection.BuildServiceProvider();

	//---------------------
	// --- DI SETUP END ---
	//---------------------

	bool isRunning = true;
	Console.WriteLine("Hello from TickTask!");

	// 4. ASK THE CONTAINER FOR THE INSTANCE
	// Instead of 'new TaskManager()', we ask the provider.
        var taskManager = serviceProvider.GetRequiredService<TaskManager>();
```

