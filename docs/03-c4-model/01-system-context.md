# C4 Level 1: System Context, the whole repository

This diagram shows the sketch collection as one box, the student who works with it, and the external tools and hardware it depends on. It is for everyone.

```mermaid
flowchart TB
    student(["<b>Student</b><br/>[Person]<br/>Writes, simulates and uploads the sketches"])
    sys["<b>Microprocessor Lab Sketches</b><br/>[Software System]<br/>Arduino sketches for the lab tasks and the assessment"]
    ide["<b>Arduino IDE</b><br/>[External System]<br/>Compiles sketches and uploads them to a board"]
    board["<b>AVR Board</b><br/>[External System: 8-bit AVR, Uno class (inferred)]<br/>Runs the sketch, drives LEDs and reads switches"]
    proteus["<b>Proteus Simulator</b><br/>[External System]<br/>Runs a sketch on a virtual board"]
    lowpower["<b>LowPower Library</b><br/>[External System: Arduino library]<br/>Provides the sleep calls powerDown and idle"]

    student -->|"Reads and edits sketches using<br/>[Text editor, Git]"| sys
    student -->|"Compiles and uploads with<br/>[Arduino IDE]"| ide
    student -->|"Simulates sketches in<br/>[Proteus project files]"| proteus
    sys -->|"Provides sketch source to<br/>[.ino files]"| ide
    ide -->|"Uploads compiled sketch using<br/>[USB]"| board
    sys -->|"Includes sleep calls from<br/>[LowPower.h]"| lowpower

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class student c4person
    class sys c4system
    class ide,board,proteus,lowpower c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Student | Person | None | Writes the sketches, checks them in simulation or on a board, and submits them |
| Microprocessor Lab Sketches | Software system | Arduino C and C++ | Holds 14 sketches for the lab tasks and the assessment |
| Arduino IDE | External system | Arduino IDE (version not recorded) | Compiles each sketch and uploads it to the board. Not called by the repository; the IDE is the tool used by hand (inferred) |
| AVR Board | External system | 8-bit AVR, Uno class (inferred from register names) | Runs the compiled sketch, drives LEDs and reads switches |
| Proteus Simulator | External system | Labcenter Proteus (version not recorded) | Runs a sketch on a virtual board using the project files in the repository (inferred from file types) |
| LowPower Library | External system | Rocket Scream "Low-Power" library, `LowPower.h` | Provides the sleep calls used by four sketches |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Student | Microprocessor Lab Sketches | Reads and edits sketches | Text editor, Git |
| Student | Arduino IDE | Compiles and uploads sketches | Arduino IDE |
| Student | Proteus Simulator | Simulates sketches | Proteus project files |
| Microprocessor Lab Sketches | Arduino IDE | Provides the sketch source | `.ino` files |
| Arduino IDE | AVR Board | Uploads the compiled sketch | USB (inferred) |
| Microprocessor Lab Sketches | LowPower Library | Calls sleep functions | `#include <LowPower.h>` |

The system has no network connection, no users and no data store. Its only output is the program that runs on the board.

**Evidence:** `Mid Term/Assisment/p5b/5b.ino`, `Mid Term/Lab Task 3/Code2/code1/code1.ino`, `Mid Term/Lab Task 2/code1Simulation.pdsprj`, `ARCHITECTURE.md`
