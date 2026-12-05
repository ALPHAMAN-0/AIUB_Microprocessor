# 5. Building block view

The repository has no code modules. Its building blocks are folders that hold exercises, and the sketches inside them. Each sketch is a standalone program.

## Level 1: folders

Diagram: [C4 Level 2: Container](../03-c4-model/02-container.md).

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Assessment sketches | Nine sketches for the assessment problems | `Mid Term/Assisment/` |
| Lab Task 1 | Handout PDF only. No sketch in the repository | `Mid Term/Lab Task 1/` |
| Lab Task 2 | Two sketches and a Proteus project | `Mid Term/Lab Task 2/` |
| Lab Task 3 | Three sketches and Proteus projects | `Mid Term/Lab Task 3/` |
| Lab Task 4 | Handout PDF only. No sketch in the repository | `Mid Term/Lab Task 4/` |
| Slides | Lecture slides (not documented in depth) | `Mid Term/Slids/` |

## Level 2: sketch groups

Diagram and components: [C4 Level 3: Component](../03-c4-model/03-component.md).

### Assessment sketches

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Biscuit counter part a | Counts 10 ms Timer1 ticks and prints the count each second | `Mid Term/Assisment/1a/1a.ino` |
| Biscuit counter part b | Counts 566 ms windows (283 ticks of 2 ms) and prints the count every 2 s | `Mid Term/Assisment/1b/1b.ino` |
| Debounced switch | Software debounce of 40 ms on pin 2. Mirrors the state on pin 11 | `Mid Term/Assisment/2b/2b.ino` |
| Biohazard interlock | Toggles one state on each press. Green (pin 8) and red (pin 9) are never on together | `Mid Term/Assisment/P3/P3.ino` |
| Timer0 LED blink | Toggles pin 1 about every 563 ms with a Timer0 compare interrupt | `Mid Term/Assisment/P4a/P4a.ino` |
| Timer1 and INT0 LEDs | Toggles pin 3 about every 542 ms. Toggles pins 10 and 11 on each falling edge of pin 2 | `Mid Term/Assisment/p4b/p4b.ino` |
| INT0 LEDs | Toggles pins 12 and 11 on each falling edge of pin 2 | `Mid Term/Assisment/p4c/p4c.ino` |
| Power-down cycle, part a | Red LED on pin 5 for 24.566 s on and 4.563 s off, then power-down for 4 s | `Mid Term/Assisment/p5a/5a.ino` |
| Power-down cycle, part b | Red LED on pin 6 for 12.567 s on and 4.537 s off, then idle for 8 s and power-down for 2 s | `Mid Term/Assisment/p5b/5b.ino` |

### Lab Task 2 sketches

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Polled timer LED | Blinks pin 8 with 2 s on and 2 s off. Uses Timer0 polling | `Mid Term/Lab Task 2/Code/code1/code1.ino` |
| Traffic light | Green 3 s on pin 12, yellow blinks four times at 0.5 s on pin 10, red 6 s on pin 8 | `Mid Term/Lab Task 2/Code/code2/code2.ino` |

### Lab Task 3 sketches

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Sleep blink (two copies) | Built-in LED 1 s on and 1 s off, then power-down for 8 s, repeated | `Mid Term/Lab Task 3/Code2/code1/code1.ino`, `Mid Term/Lab Task 3/Code2/code3/code3.ino` |
| Switch chase | Lights pins 2 to 7 one per second. A switch change on pin 8 turns all off and restarts the chase | `Mid Term/Lab Task 3/Code2/Code2/Code2.ino` |

## Important interfaces between blocks

The sketches do not call each other. The only shared interfaces are the board pins, the hardware timers, the interrupt vectors and the LowPower library.

**Evidence:** `Mid Term/Assisment/1a/1a.ino`, `Mid Term/Assisment/1b/1b.ino`, `Mid Term/Assisment/p5a/5a.ino`, `Mid Term/Assisment/p5b/5b.ino`, `Mid Term/Lab Task 2/Code/code2/code2.ino`, `Mid Term/Lab Task 3/Code2/Code2/Code2.ino`
