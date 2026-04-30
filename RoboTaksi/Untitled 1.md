---
tags:
aliases:
created: 2026-03-15 14:49:00
modified: 2026-03-16 10:37:13
visit-later: true
parent:
uid:
---
# Relationship guide

## Key relationships
Inheritance
Compose
Depends On

### Inheritance / realization
- `FSM` realizes `StateMachine`.
- `RosInputAdapter` realizes `InputProvider`.
- `RosOutputAdapter` realizes `OutputHandler`.

### Composition
- `FSMNode` **composes** `FSM`, `RosInputAdapter`, and `RosOutputAdapter`.
- `FSMInputs` **composes** `SensorSnapshot`, `MissionSnapshot`, and `SystemSnapshot`.

Composition was chosen because these objects are part of the owning object's lifecycle.
If `FSMNode` goes away, its adapters and internal FSM should also go away.

### Association / dependency
- `FSM` depends on `FSMInputs` and returns `FSMOutput`.
- `RosOutputAdapter` depends on `FSMOutput`.
- `FSMOutput` depends on `RobotState`, `MotionCommand`, and `AvoidanceStatus` for typing.
- `SystemSnapshot` depends on `HealthStatus` for typing.

## Architecture reading order
1. `FSMNode` is the ROS-facing orchestrator.
2. `RosInputAdapter` translates incoming ROS events into `FSMInputs`.
3. `FSM` reads `FSMInputs` and determines the next state and output.
4. `RosOutputAdapter` is the output-side seam where publishing or command dispatch can be centralized.

## Why interfaces are here
The interfaces are intentionally small:
- `StateMachine` defines the FSM contract.
- `InputProvider` defines how a latest input snapshot is obtained.
- `OutputHandler` defines how FSM output leaves the core.


