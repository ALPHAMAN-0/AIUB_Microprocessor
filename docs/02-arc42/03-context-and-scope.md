# 3. Context and scope

The sketches sit between a student and a board. The repository has no users, no service and no data store. It is the record of the student's work on each exercise.

## Business context

| Partner | Input to the system | Output from the system |
|---------|---------------------|------------------------|
| Student | Problem statement, handout PDF, sketch text | The `.ino` sketch and, in the simulation folders, the Proteus project |
| Course staff (inferred) | Submitted sketch | Marks (not in the repository) |
| Repository reviewer | This repository | Review of the docs and the code |

## Technical context

The sketch runs on an AVR board. It reads switches, drives LEDs, prints text over Serial and sleeps through a library.

Diagram: [C4 Level 1: System Context](../03-c4-model/01-system-context.md).

### Interfaces

| Interface | Used by | Detail |
|-----------|---------|--------|
| Digital pins | All sketches | Output to LEDs. Input from switches (pin 2 in several sketches, pin 8 in the Lab Task 3 switch chase sketch) |
| Hardware timers | Timer sketches | Timer0 and Timer1 registers. See [section 8](08-crosscutting-concepts.md#timing) |
| External interrupt INT0 | `p4b`, `p4c` | Falling edge on pin 2 |
| Serial | `1a`, `1b` | `Serial.begin(9600)` with prints to the serial monitor |
| LowPower library | `5a`, `5b`, Lab Task 3 `code1`, `code3` | `powerDown` and `idle` sleep calls |
| Proteus | Lab folders with `.pdsprj` files | Simulation of the sketch on a virtual board |

The sketches have no network interface.

## Scope

- **Inside:** the 14 `.ino` sketches, their folder layout and the constants they use.
- **Outside:** the lab handout PDFs and lecture slides (described only), the Proteus binaries, the Arduino IDE, the board and the course marking.

**Evidence:** `Mid Term/Assisment/1a/1a.ino`, `Mid Term/Assisment/2b/2b.ino`, `Mid Term/Assisment/p4b/p4b.ino`, `Mid Term/Assisment/p4c/p4c.ino`, `Mid Term/Lab Task 3/Code2/Code2/Code2.ino`
