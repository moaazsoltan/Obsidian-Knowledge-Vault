---
tags:
aliases:
created: 2026-03-15 14:39:39
modified: 2026-03-16 10:35:42
visit-later: true
parent:
uid:
---
# Pub/Sub vs Observer Pattern

## Brief summary
Both **Publish/Subscribe (Pub/Sub)** and **Observer** solve a similar problem: they let one part of the system notify other parts when something changes.

The difference is mainly **where and how they are used**:

- **Observer** is usually an **in-process design pattern**. Objects inside the same application notify other objects directly.
- **Pub/Sub** is usually a **message-based architectural pattern**. Components communicate through a broker, event bus, or middleware such as **ROS topics**.

For our robot architecture, this means:

- Use **Pub/Sub** for communication **between ROS nodes / subsystems**.
- Use **Observer** only **inside a single node/process** when object-level notifications are actually useful.

---

## Simple mental model

### Observer
A subject keeps a list of observers and directly calls their update methods.

Example:
- `LidarProcessor` detects a change
- It directly notifies `FSMController`
- `FSMController` reacts immediately

This is simple, but it creates a more direct relationship between objects.

### Pub/Sub
A publisher sends a message to a topic. Any subscriber listening to that topic receives it.

Example:
- Lidar node publishes to `/obstacle_distance`
- Perception node publishes to `/obstacle_detected`
- FSM node subscribes to those topics and decides what to do

This is more distributed and better aligned with ROS.

---

## Comparison table

| Aspect               | Observer Pattern                                                    | Pub/Sub                                            |
| -------------------- | ------------------------------------------------------------------- | -------------------------------------------------- |
| Typical scope        | Inside one process / one application                                | Across nodes, services, or distributed components  |
| Coupling             | Lower than direct calls, but subject still knows observer interface | Very loose coupling through topics/messages        |
| Communication style  | Direct object notification                                          | Indirect event/message passing                     |
| Scalability          | Limited for larger distributed systems                              | Much better for multi-node and modular systems     |
| ROS fit              | Not native                                                          | Native and expected                                |
| Debugging            | Easier at small scale                                               | Can be harder due to async message flow            |
| Performance          | Very lightweight in-process                                         | Slight overhead from middleware/serialization      |
| Reliability features | Usually manual                                                      | ROS ecosystem gives queues, tooling, introspection |
| Flexibility          | Good for local object events                                        | Excellent for replacing/adding nodes later         |
| Testing              | Simple for unit tests                                               | Strong for integration and system tests            |

---

## Trade-offs clearly explained

## Why Observer is attractive

### Pros
- Very easy to understand and implement
- Good for small, local, object-level interactions
- Lightweight because there is no messaging middleware
- Great when everything lives in the same Python process

### Cons
- Not ideal once the system becomes distributed
- Can become messy if many objects observe each other
- Harder to scale into separate ROS nodes later
- The notification chain can become hidden and harder to reason about
- Less aligned with ROS tools and conventions

**Best use case:** internal notifications inside one node, where a few classes need to react to state changes.

---

## Why Pub/Sub is attractive

### Pros
- Matches ROS architecture naturally
- Decouples producers from consumers
- Easy to add new subscribers without changing publishers
- Better for modularity, team collaboration, and future scaling
- Easier to inspect at system level using ROS tools
- Works well when sensors, planning, FSM, and control are separate nodes

### Cons
- More architectural overhead than plain observer
- Async message flow can make debugging harder at first
- Message definitions and topic design need discipline
- Overkill for very small local interactions inside one class/module

**Best use case:** communication between sensors, perception, planner, FSM, and control nodes.

---

## What this means for our system

For a robot stack with:
- sensors
- perception
- planner
- FSM
- control

**Pub/Sub is the better primary architecture** because these parts naturally behave like separate producers and consumers of data.

Example:
- Sensors publish environment data
- Perception publishes obstacle events
- Planner publishes path status
- FSM subscribes to all relevant inputs and publishes commands or target state
- Control subscribes to FSM outputs

This keeps the system modular and ROS-friendly.

---

## Recommendation for the team

### Recommended approach
Use **Pub/Sub as the main system architecture**.

Use **Observer only internally** within a node **if there is a real need** for object-level notifications.

That gives us a clean rule:

- **Between nodes:** Pub/Sub
- **Inside a node:** direct method calls first, Observer only when it clearly improves structure

---

## Practical decision

If the goal is a clean ROS-based FSM architecture, then:

**Choose Pub/Sub as the default pattern.**

Why:
- It matches ROS natively
- It scales better as the project grows
- It keeps modules loosely coupled
- It is easier to explain as a system architecture in diagrams and team discussions

Observer is still useful, but it should be treated as a **local implementation detail**, not the main architecture.

---

## One-line conclusion for the meeting

**Observer is better for local object notifications; Pub/Sub is better for system-level communication. For our ROS robot architecture, Pub/Sub should be the main pattern.**
