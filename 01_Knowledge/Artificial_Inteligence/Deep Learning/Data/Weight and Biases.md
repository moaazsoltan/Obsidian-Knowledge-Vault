---
aliases: a30f2ad1-93d1-47ee-942f-a49964ff8b29
modified: 2026-02-04 17:00:36
---
- Weight and biases represent the trainable parameters in an ANN
- Numeric Values
- Each input for each node has a weight associated with it
- Each node has a bias associated with it
 ![[01_Knowledge/Artificial_Inteligence/attachments/Pasted image 20250511030911.png]]
 ![[01_Knowledge/Artificial_Inteligence/attachments/Pasted image 20250511031037.png]]
 
```mermaid
flowchart LR
    %% Column Definitions
    subgraph C1[Column 1]
        1((1))
        2((2))
        3((3))
    end

    subgraph C2[Column 2]
        4((4))
        5((5))
    end

    subgraph C3[Column 3]
        6((6))
        7((7))
        8((8))
    end

    subgraph C4[Column 4]
        9((9))
        10((10))
    end

    %% Cross-Column Connections
    %% C1 → C2
    1 --> 4
    1 --> 5
    2 --> 5
    3 --> 4

    %% C2 → C3
    4 --> 6
    4 --> 7
    5 --> 7
    5 --> 8

    %% C3 → C4
    6 --> 9
    7 --> 10
    8 --> 9

    %% Styling
    style C1 fill:#ff9,stroke:#333
    style C2 fill:#9f9,stroke:#333
    style C3 fill:#99f,stroke:#333
    style C4 fill:#f99,stroke:#333
```
