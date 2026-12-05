# 3. Context and scope

## Business context

Each sketch answers one lab task or one assessment problem in the microprocessor course. The student writes the sketch, checks it in simulation or on a board, and submits it. The repository is the record of that work. It has no users, no service and no data store.

| Partner | Input | Output |
|---------|-------|--------|
| Student author | Problem statement, handout PDF | `.ino` sketch, Proteus project |
| Course staff (inferred) | Submitted sketch | Marks (not in repository) |
| Repository reviewer | This repository | Review of docs and code |

## Technical context

The sketch runs on an AVR board. It reads switches, drives LEDs, sends text over Serial and sleeps through a library.

```mermaid
flowchart LR
  Student["Student author"] -->|"edits sketch"| IDE["Arduino IDE"]
  IDE -->|"compiles and uploads"| Board["AVR board"]
  IDE -->|"installs"| LP["LowPower library"]
  Student -->|"edits project"| Proteus["Proteus simulation"]
  Proteus -->|"simulates sketch"| Board
  Board -->|"drives LEDs"| LEDs["LEDs on digital pins"]
  Switch["Push switch"] -->|"input on pin 2 or 8"| Board
  Board -->|"text at 9600 baud"| Monitor["Serial monitor"]
```

### Interfaces

| Interface | Used by | Detail |
|-----------|---------|--------|
| Digital pins | All sketches | Output to LEDs. Input from switches (pin 2 in several sketches, pin 8 in the Lab Task 3 switch chase sketch) |
| Hardware timers | Timer sketches | Timer0 and Timer1 registers. See [section 8](08-crosscutting-concepts.md) |
| External interrupt INT0 | `p4b`, `p4c` | Falling edge on pin 2 |
| Serial | `1a`, `1b` | `Serial.begin(9600)` with prints to the serial monitor |
| LowPower library | `5a`, `5b`, Lab Task 3 `code1`, `code3` | `powerDown` and `idle` sleep calls |
| Proteus | Lab folders with `.pdsprj` files | Simulation of the sketch on a virtual board |

The sketches have no network interface.
