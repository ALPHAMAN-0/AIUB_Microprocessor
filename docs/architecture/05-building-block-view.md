# 5. Building block view

The repository has no code modules. Its building blocks are folders that hold exercises. Each sketch is a standalone program.

## Level 1: folders

```mermaid
flowchart TD
  Root["Repository root"] --> MT["Mid Term folder"]
  MT --> AS["Assessment sketches"]
  MT --> L1["Lab Task 1 handout only"]
  MT --> L2["Lab Task 2 sketches"]
  MT --> L3["Lab Task 3 sketches"]
  MT --> L4["Lab Task 4 handout only"]
  MT --> SL["Slides not documented"]
```

| Block | Responsibility | Source path |
|-------|----------------|--------------|
| Assessment sketches | Nine sketches for the assessment problems | `Mid Term/Assisment/` |
| Lab Task 1 | Handout PDF only. No sketch in the repository | `Mid Term/Lab Task 1/` |
| Lab Task 2 | Two sketches and Proteus projects | `Mid Term/Lab Task 2/` |
| Lab Task 3 | Three sketches and Proteus projects | `Mid Term/Lab Task 3/` |
| Lab Task 4 | Handout PDF only. No sketch in the repository | `Mid Term/Lab Task 4/` |
| Slides | Lecture slides (not documented) | `Mid Term/Slids/` |

## Level 2: sketch groups

```mermaid
flowchart TD
  AS["Assessment sketches"] --> G1["Timer counters 1a and 1b"]
  AS --> G2["Switch and interrupt input 2b P3 p4c"]
  AS --> G3["Timer and interrupt LEDs P4a and p4b"]
  AS --> G4["Sleep cycles 5a and 5b"]
  L2["Lab Task 2 sketches"] --> G5["Polled timer LED code1"]
  L2 --> G6["Traffic light code2"]
  L3["Lab Task 3 sketches"] --> G7["Sleep blink code1 and code3"]
  L3 --> G8["Switch chase Code2"]
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Biscuit counter part a | Counts 10 ms Timer1 ticks and prints the count each second | `Mid Term/Assisment/1a/1a.ino` |
| Biscuit counter part b | Counts 566 ms windows (283 ticks of 2 ms) | `Mid Term/Assisment/1b/1b.ino` |
| Debounced switch | Software debounce of 40 ms on pin 2. Mirrors the state on pin 11 | `Mid Term/Assisment/2b/2b.ino` |
| Biohazard interlock | Toggles one state on each press. Green and red are never on together | `Mid Term/Assisment/P3/P3.ino` |
| Timer0 LED blink | Blinks pin 1 every 563 ms with a Timer0 compare interrupt | `Mid Term/Assisment/P4a/P4a.ino` |
| Timer1 and INT0 LEDs | Blinks pin 3 every 542 ms. Toggles pins 10 and 11 on each press of pin 2 | `Mid Term/Assisment/p4b/p4b.ino` |
| INT0 LEDs | Toggles pins 12 and 11 on each falling edge of pin 2 | `Mid Term/Assisment/p4c/p4c.ino` |
| Power-down cycle (original) | Red LED on pin 5 with power-down sleep. Kept as the original listing | `Mid Term/Assisment/p5a/5a.ino` |
| Power-down cycle (corrected) | Red LED on pin 6 with idle and power-down sleep | `Mid Term/Assisment/p5b/5b.ino` |
| Polled timer LED | Blinks pin 8 with 2 s on and 2 s off. Uses Timer0 polling | `Mid Term/Lab Task 2/Code/code1/code1.ino` |
| Traffic light | Green 3 s on pin 12, yellow blinks on pin 10, red 6 s on pin 8 | `Mid Term/Lab Task 2/Code/code2/code2.ino` |
| Sleep blink (two copies) | Built-in LED 1 s on and off, then power-down for 8 s | `Mid Term/Lab Task 3/Code2/code1/code1.ino`, `Mid Term/Lab Task 3/Code2/code3/code3.ino` |
| Switch chase | Lights pins 2 to 7 one per second. A switch change on pin 8 restarts the chase | `Mid Term/Lab Task 3/Code2/Code2/Code2.ino` |
