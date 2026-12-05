# C4 Level 2: Container, inside the sketch collection

This diagram zooms into the system box. Each sketch group is a container: a separately built program that runs on its own board. It is for technical readers.

```mermaid
flowchart TB
    student(["<b>Student</b><br/>[Person]<br/>Writes and uploads the sketches"])
    subgraph boundary ["Microprocessor Lab Sketches [Software System]"]
        assess["<b>Assessment Sketches</b><br/>[Container: Arduino C and C++]<br/>Nine programs for the assessment problems"]
        lab2["<b>Lab Task 2 Sketches</b><br/>[Container: Arduino C and C++]<br/>Two programs: polled timer LED and traffic light"]
        lab3["<b>Lab Task 3 Sketches</b><br/>[Container: Arduino C and C++]<br/>Three programs: sleep blink and switch chase"]
        proj[("<b>Proteus Simulation Projects</b><br/>[Container: Proteus project files]<br/>Circuit files for simulating the sketches")]
    end
    ide["<b>Arduino IDE</b><br/>[External System]"]
    board["<b>AVR Board</b><br/>[External System: 8-bit AVR]"]
    simu["<b>Proteus Simulator</b><br/>[External System]"]
    lowpower["<b>LowPower Library</b><br/>[External System]"]

    student -->|"Edits and uploads using<br/>[Arduino IDE]"| ide
    student -->|"Opens and runs<br/>[Proteus]"| proj
    ide -->|"Compiles and uploads<br/>[USB]"| assess
    ide -->|"Compiles and uploads<br/>[USB]"| lab2
    ide -->|"Compiles and uploads<br/>[USB]"| lab3
    assess -->|"Runs as firmware on<br/>[Arduino C]"| board
    lab2 -->|"Runs as firmware on<br/>[Arduino C]"| board
    lab3 -->|"Runs as firmware on<br/>[Arduino C]"| board
    assess -->|"Calls powerDown and idle<br/>[LowPower.h]"| lowpower
    lab3 -->|"Calls powerDown and idle<br/>[LowPower.h]"| lowpower
    proj -->|"Opens and simulates<br/>[.pdsprj]"| simu

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class student c4person
    class assess,lab2,lab3 c4container
    class proj c4container
    class ide,board,simu,lowpower c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Student | Person | None | Writes and checks the sketches |
| Assessment Sketches | Container | Arduino C and C++ | Nine `.ino` programs in `Mid Term/Assisment/`, one per problem part |
| Lab Task 2 Sketches | Container | Arduino C and C++ | Two `.ino` programs in `Mid Term/Lab Task 2/Code/` |
| Lab Task 3 Sketches | Container | Arduino C and C++ | Three `.ino` programs in `Mid Term/Lab Task 3/Code2/` |
| Proteus Simulation Projects | Container (data store) | Proteus project files (`.pdsprj`) | Circuit files that sit at the lab folder level and simulate the sketches (inferred) |
| Arduino IDE | External system | Arduino IDE | Compiles and uploads sketches |
| AVR Board | External system | 8-bit AVR, Uno class (inferred) | Runs the sketches, drives LEDs and reads switches |
| Proteus Simulator | External system | Labcenter Proteus | Runs a project as a virtual board |
| LowPower Library | External system | Rocket Scream Low-Power | Sleep calls for `powerDown` and `idle` |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Student | Arduino IDE | Edits, compiles and uploads | Arduino IDE |
| Student | Proteus Simulation Projects | Opens the simulation | Proteus |
| Arduino IDE | Each sketch group | Compiles and uploads one sketch at a time | USB |
| Each sketch group | AVR Board | Runs as firmware | Arduino C |
| Assessment Sketches, Lab Task 3 Sketches | LowPower Library | Calls sleep functions | `LowPower.h` |
| Proteus Simulation Projects | Proteus Simulator | Simulates the circuit | `.pdsprj` |

The Lab Task 2 sketches do not use the LowPower library. They use Timer0 polling instead.

**Evidence:** `Mid Term/Assisment/p5a/5a.ino`, `Mid Term/Lab Task 2/Code/code2/code2.ino`, `Mid Term/Lab Task 3/Code2/code3/code3.ino`, `Mid Term/Lab Task 2/code1Simulation.pdsprj`
