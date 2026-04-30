---
tags:
aliases:
created: 2026-01-14 02:20:14
modified: 2026-01-14 02:20:14
visit-later: true
parent:
uid:
---
```mermaid
classDiagram
    %% The UI only talks to the Manager (Facade)
    class UI_Layer {
        +UserInput()
        +DisplayMessage()
    }

    %% The Facade hides the complexity
    class ConnectionManager {
        <<Facade>>
        -List~IConnection~ activeConnections
        +StartHosting(port)
        +ConnectToPeer(ip)
        +BroadcastMessage(msg)
    }

    %% The actual worker
    class IConnection {
        <<Interface>>
        +Guid ConnectionId
        +SendAsync(data)
        +Disconnect()
        +State CurrentState
    }

    UI_Layer --> ConnectionManager : Calls
    ConnectionManager "1" *-- "*" IConnection : Manages / Owns
```


