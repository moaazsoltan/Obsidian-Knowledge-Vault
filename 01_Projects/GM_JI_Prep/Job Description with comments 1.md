---
tags:
aliases: de0ff66d-126f-48d9-a58e-dddbc72218ec
created: 2025-08-09 05:29:42
modified: 2025-08-09 05:29:42
visit-later: true
parent:
---
## About the job

Combine the principles of the circular economy with technology, we’re on our way to becoming the largest tech company in the country.

**Qualifications**

- Minimum 4 years of experience in enterprise-level application development using .NET (C#)
	- I have worked on a few API optimisations in AriKent and Teknokent start ups
- Proficiency in modern .NET architectures (preferably .NET 9)
		- Unsure yet
- Familiarity with other programming languages such as PHP (Laravel), Java, or Go is a plus
	- I have worked with Java for data structures and Algorithms 1 and 2 classes
	- I have used Laravel for an Education based learning Management system that catered to 3000 students.
	- I set up the basic design and implementation for the project before fully handing over the project to another team
- Practical experience with Hexagonal (Ports & Adapters) or similar modern software architectures
	- I under the theory of this. but I should summarise it
- Experience developing applications within microservice-based systems
- Hands-on experience with messaging/stream processing platforms such as Confluent Kafka or similar
- Experience working with Elasticsearch or similar search, logging, and analytics platforms
- Strong theoretical knowledge and practical experience with relational databases (particularly MySQL or PostgreSQL)
- Strong hands-on experience with Kubernetes — including developing, deploying, and operating containerized applications on Kubernetes clusters
- Actively involved in application development and deployment processes on Kubernetes environments
- Interest or knowledge in event-driven and asynchronous architectures
- Strong team collaboration skills, with a focus on documentation and adherence to clean code principles
- Interest in Domain-Driven Design (DDD); has adopted or is motivated to grow in domain-oriented design practices
- Ability to effectively and ethically integrate AI-based tools (e.g., GitHub Copilot, ChatGPT, Codex) into the software development lifecycle
- Actively uses AI-powered coding assistants to enhance productivity and maintain code quality

  
**Preferred Qualifications**

- Experience with test automation and CI/CD pipelines
- Experience with NoSQL technologies (e.g., MongoDB, Redis)
- Hands-on experience developing applications on cloud-native platforms such as Azure, AWS, or GCP
- Interest or experience with observability technologies such as OpenTelemetry or similar

  

If you’re ready to make a difference in the sustainable tech world and be part of Getmobil’s exciting journey, we’d love to hear from you!

___
Based on your situation (10 days prep, no prior C#, but passed HR screening), here's a focused battle plan prioritizing **maximum interview impact**:

### ⚠️ Critical Priorities (Days 1-7)
1. **C#/.NET 9 Crash Course (60% of time):**
   - **Syntax & OOP:** Use [Microsoft's C# Fundamentals](https://learn.microsoft.com/en-us/dotnet/csharp/) and [Codecademy's C# Course](https://www.codecademy.com/learn/learn-c-sharp). Focus on:
     - Classes, interfaces, inheritance
     - Async/await (`Task<T>`)
     - LINQ (collections/lambda expressions)
     - Dependency Injection
   - **.NET 9 Features:** Study [.NET 9 Highlights](https://devblogs.microsoft.com/dotnet/announcing-dotnet-9-preview-4/) - focus on:
     - Minimal APIs
     - Cloud-native enhancements
     - Performance improvements
   - **Build a Microservice:** Create a simple weather API using .NET 9 Minimal API + Docker. Deploy to Azure/AWS free tier.

2. **Architecture Concepts (30% of time):**
   - **Hexagonal Architecture:** Watch [this 15-min explainer](https://youtu.be/th4AgBcrEHA). Prepare to discuss:
     - How it decouples core logic from infrastructure
     - Differences from layered architecture
   - **Domain-Driven Design (DDD):** Read [DDD Quickly Guide](https://www.infoq.com/minibooks/domain-driven-design-quickly/). Focus on:
     - Bounded Contexts
     - Aggregates
     - Ubiquitous Language
   - **Event-Driven Systems:** Understand Kafka basics - [Confluent Kafka 101](https://developer.confluent.io/learn-kafka/). Key terms: producers, consumers, topics.

3. **Kubernetes Essentials (10% of time):**
   - Study core concepts: Pods, Deployments, Services, Ingress
   - Use [Katacoda Kubernetes Tutorial](https://www.katacoda.com/courses/kubernetes) (hands-on in browser)
   - Understand **how .NET apps containerize** (Dockerfile basics)

### 📝 Interview Strategy (Days 8-10)
- **Leverage Transferable Skills:** Map your PHP/Java experience to C# concepts:
  > "In Java/PHP I used [X pattern], which aligns with C#'s [Y feature] for [Z purpose]."
  
- **AI Tool Discussion:** Prepare examples of using ChatGPT/Copilot ethically:
  > "I use AI for boilerplate generation and documentation, but always validate outputs with test cases."

- **Honesty Framework:** Address lack of C# experience proactively:
  > "While I'm new to C#, I've built similar systems in [PHP/Java]. I've spent the last week developing a .NET 9 microservice [show code], and I'm confident I can accelerate my learning with your mentorship."

- **Ask Strategic Questions:**
  - "How do you implement Hexagonal Architecture in your .NET services?"
  - "What's your approach to DDD bounded contexts in the current system?"

### ✅ What to Skip
- **Leetcode:** Not useful here. Focus on architecture discussions.
- **Deep Kubernetes Ops:** Surface-level understanding suffices.
- **NoSQL Databases:** Mention awareness but don't prioritize.

### 🌟 Key Preparation Targets
| Topic          | What to Know for Interview                          | Time Investment |
|----------------|-----------------------------------------------------|-----------------|
| **C#/.NET 9**  | Basic syntax, DI, async, LINQ, Minimal APIs        | 25 hours        |
| **Hexagonal**  | Ports/Adapters diagram, benefits over MVC          | 5 hours         |
| **DDD**        | Bounded Contexts, Aggregates (high-level only)     | 3 hours         |
| **Kubernetes** | Pods/Deployments/Services concepts                 | 3 hours         |
| **Kafka**      | Producer/Consumer model, event streaming purpose   | 2 hours         |

### 🚨 Sample Interview Answers
**On lacking C# experience:**
> "I'm transparent about being new to C#, but I've already built [show microservice project] using modern .NET 9 patterns. My experience with PHP microservices and Java OOP means core concepts transfer directly. I'm prepared to pair with senior devs and complete intensive upskilling."

**On architecture:**
> "In my previous role, we implemented Hexagonal Architecture in PHP using ports like REST API endpoints and adapters like database repositories. I'd apply this same approach in C# using interfaces for core domain isolation."

### Tools to Use
- [.NET Fiddle](https://dotnetfiddle.net/) - Quick C# experiments
- [Katacoda](https://www.katacoda.com/) - Kubernetes labs
- [Confluent Kafka Tutorials](https://developer.confluent.io/tutorials/) - Basics in <2 hrs

**You'll succeed by showing:**  
✅ Passion for modern architectures  
✅ Rapid learning capability (proven by your 10-day output)  
✅ Strategic understanding of their tech stack priorities  

Focus on **conceptual depth over syntax perfection**. The hiring team expects growth - your job is to prove you'll learn faster than others.