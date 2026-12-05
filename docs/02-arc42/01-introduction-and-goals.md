# 1. Introduction and goals

The sketches solve the lab tasks and the assessment problems of a microprocessor course. They run on an 8-bit AVR board. Each sketch is one program for one problem, and the sketch header comment names the problem where one is given.

## Requirements overview

The sketches do the following. The full list with IDs is in the [RTM](../05-rtm/README.md).

- Count timed events with a hardware timer and print the count (FR-01, FR-02, FR-15).
- Read a switch, debounce it and mirror it on an LED (FR-03).
- Run a two-state lab light that never shows both states at once (FR-04).
- Blink LEDs at exact periods using Timer0 or Timer1 interrupts, with and without switch input (FR-05 to FR-07).
- Repeat LED cycles with long on and off times, with power-down and idle sleep (FR-08, FR-09, FR-12).
- Run a traffic light and a timed LED blink with polled timers (FR-10, FR-11).
- Chase lights along a row of pins and restart when a switch changes (FR-13).

## Scope

In scope: the 14 `.ino` sketches and the folder layout that holds them.

Present but not documented in depth: lab handout PDFs, lecture slides (`Mid Term/Slids/`) and Proteus project files (`.pdsprj`) with their backup and workspace files. The Proteus files are mentioned only where they affect how a sketch is run.

## Key features

The sketches fall into four groups. Each group shows one idea from the course.

| Group | What it shows | Sketches |
|-------|---------------|----------|
| Timer counting | Exact periods from Timer1 compare-match interrupts | `Mid Term/Assisment/1a/1a.ino`, `Mid Term/Assisment/1b/1b.ino` |
| Switch input and interrupts | Debounce, interlock logic, INT0 external interrupt | `Mid Term/Assisment/2b/2b.ino`, `Mid Term/Assisment/P3/P3.ino`, `Mid Term/Assisment/p4c/p4c.ino` |
| Timed LED sequences | Timer0 and Timer1 LED blinks, traffic light, LED chase | `Mid Term/Assisment/P4a/P4a.ino`, `Mid Term/Assisment/p4b/p4b.ino`, `Mid Term/Lab Task 2/Code/code1/code1.ino`, `Mid Term/Lab Task 2/Code/code2/code2.ino`, `Mid Term/Lab Task 3/Code2/Code2/Code2.ino` |
| Sleep and power saving | Power-down and idle sleep cycles with the LowPower library | `Mid Term/Assisment/p5a/5a.ino`, `Mid Term/Assisment/p5b/5b.ino`, `Mid Term/Lab Task 3/Code2/code1/code1.ino`, `Mid Term/Lab Task 3/Code2/code3/code3.ino` |

## Quality goals

| Priority | Quality goal | Motivation |
|----------|--------------|------------|
| 1 | Reliability in timing (ISO 25010: reliability and performance efficiency). Intervals match the arithmetic in the sketch comments. NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) | The counting and blink sketches exist to produce exact periods (inferred from the comments) |
| 2 | Energy efficiency (performance efficiency). Sleep sketches turn off the ADC and the brown-out detector during power-down. NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) | The power-down exercises are about saving power (inferred from the sketch names and comments) |
| 3 | Maintainability for a student (maintainability). Pins and times are named constants and the comments explain the timer arithmetic. NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) | Inferred from the code and comments; the repository has no written quality statement |

## Stakeholders

| Role | Expectation |
|------|-------------|
| Course instructor (inferred) | Each sketch meets its problem statement, and the solutions can be checked by reading |
| Student author | Writes, simulates and uploads the sketches. Needs them to open alone in the Arduino IDE |
| Repository reviewer | Reads the public repository and its docs |

**Evidence:** `Mid Term/Assisment/1a/1a.ino`, `Mid Term/Assisment/p5b/5b.ino`, `Mid Term/Assisment/P4a/P4a.ino`, `Mid Term/Lab Task 2/Code/code1/code1.ino`
