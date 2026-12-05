# 2. Architecture constraints

The sketches are constrained by the course hardware, the Arduino toolchain and the course rules. The tables below list each constraint with its evidence.

## Technical constraints

| Constraint | Detail | Source |
|------------|--------|--------|
| Language | Arduino C and C++ (`.ino` files, `#include` for libraries) | `Mid Term/Assisment/P3/P3.ino` |
| Target board | 8-bit AVR, ATmega328P class (inferred from register names such as `TCCR1B`, `UBRR0` and vector names such as `TIMER1_COMPA_vect`). The Lab 1 handout names the Uno R3 and the Mega 2560 | `Mid Term/Assisment/1a/1a.ino`, `Mid Term/Lab Task 1/LAB 1.pdf` |
| Clock | Parts a and b of the biscuit counter (1a, 1b) assume 14 MHz, as their problem statement does. The other timer sketches assume 16 MHz (inferred from their timer arithmetic) | `Mid Term/Assisment/1a/1a.ino`, `Mid Term/Assisment/P4a/P4a.ino` |
| External library | Rocket Scream "Low-Power" library (`LowPower.h`), installed through the Arduino Library Manager. Named in a comment; version not recorded | `Mid Term/Assisment/p5a/5a.ino` |
| Authoring tool | Arduino IDE (inferred: the sketches are `.ino` files and the comment in 5a refers to the IDE Library Manager) | `Mid Term/Assisment/p5a/5a.ino` |
| Simulation tool | Labcenter Proteus project files next to the lab code | `Mid Term/Lab Task 2/code1Simulation.pdsprj` |
| No build system | No package manifest, Makefile, PlatformIO file or CI file exists | Repository root |
| No tests | No test files exist | Repository root |

## Organisational constraints

- The sketches are coursework. Several header comments refer to assessment problems and problem numbers.
- The repository is public. Some files carry personal data in comments and file names. See [section 11](11-risks-and-technical-debt.md).
- Deadlines are not stated in the repository. Not applicable: no other organisational constraint is visible.

## Conventions

- One folder per exercise. The folder holds one sketch, named after the folder. Exceptions: the folders `p5a` and `p5b` hold `5a.ino` and `5b.ino`.
- Pin numbers follow each problem statement. Comments in the sketches name the pins.
- Lab handout PDFs use mixed names (`LAB 1.pdf` to `LAB 3.pdf`, `Lab 4.pdf`).
- Folder names keep the spelling used in the course (`Assisment`, `Slids`). The docs keep the same spelling in every path.
- Sketch comments use plain ASCII headers, English text and short inline notes.

**Evidence:** `Mid Term/Assisment/1a/1a.ino`, `Mid Term/Assisment/P4a/P4a.ino`, `Mid Term/Assisment/p5a/5a.ino`, `Mid Term/Lab Task 2/code1Simulation.pdsprj`, `Mid Term/Lab Task 1/LAB 1.pdf`
