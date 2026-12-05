# C4 Deployment: where the sketches run

This supplementary diagram shows the only deployment path the repository implies: a person compiles a sketch on a computer with the Arduino IDE and uploads it over USB to a board. The repository contains no hosting, container or CI configuration. Production hosting is not applicable.

```mermaid
flowchart TB
    subgraph laptop ["Developer computer [Deployment node: Arduino IDE]"]
        ideI["<b>Arduino IDE</b><br/>[External System]<br/>Compiles the sketch"]
        artifact["Compiled sketch (inferred binary)"]
        ideI -->|"Produces<br/>[Build output]"| artifact
    end
    subgraph boardNode ["AVR board [Deployment node: 8-bit AVR, Uno class (inferred)]"]
        fw["<b>Sketch firmware</b><br/>[Container: Arduino C and C++]<br/>Runs one sketch"]
    end
    artifact -->|"Uploads using<br/>[USB]"| fw

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    classDef c4artifact fill:#ffffff,stroke:#438dd5,color:#000000,stroke-dasharray:3 3
    class fw c4container
    class ideI c4external
    class artifact c4artifact
    style laptop fill:none,stroke:#444444
    style boardNode fill:none,stroke:#444444
```

Legend: the dashed box is the compiled artifact, which the IDE produces. The compiled file is not stored in the repository.

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Developer computer | Deployment node | Desktop computer, operating system not recorded | Runs the Arduino IDE and holds a clone of the repository |
| Arduino IDE | External system | Arduino IDE | Compiles and uploads |
| Compiled sketch | Artifact | Binary file (inferred) | The program sent to the board |
| AVR board | Deployment node | 8-bit AVR, Uno class (inferred) | Runs one sketch at a time |
| Sketch firmware | Container | Arduino C and C++ | The running sketch |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Arduino IDE | Compiled sketch | Produces the binary | Build output |
| Compiled sketch | Sketch firmware | Uploads the program | USB |

Each sketch is uploaded by hand. The board type is not written in the repository. The Lab 1 handout names an Arduino Uno R3 or a Mega 2560 as the board for the lab work.

**Evidence:** `Mid Term/Lab Task 1/LAB 1.pdf`, `Mid Term/Assisment/p5a/5a.ino`, `ARCHITECTURE.md`
