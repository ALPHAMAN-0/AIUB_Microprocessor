# 7. Deployment view

The repository is not deployed. Its sketches are built and run on a board by hand. No build script, container, hosting target or CI workflow exists.

## Build and upload (inferred from file types and comments)

1. Open one sketch in the Arduino IDE. For example `Mid Term/Assisment/P3/P3.ino`.
2. For sketches that include `LowPower.h`, install the Rocket Scream "Low-Power" library from the Library Manager. These are `Mid Term/Assisment/p5a/5a.ino`, `Mid Term/Assisment/p5b/5b.ino`, `Mid Term/Lab Task 3/Code2/code1/code1.ino` and `Mid Term/Lab Task 3/Code2/code3/code3.ino`.
3. Compile and upload to an AVR board. The board type is not written in the repository (inferred: Uno class).

Each sketch is compiled and uploaded on its own. Nothing else is needed.

## Simulation

Proteus project files sit at the lab folder level, next to the code folders. One example is `Mid Term/Lab Task 2/code1Simulation.pdsprj`. Open the project in Proteus, then run the matching sketch on the virtual board.

## Pins used

| Sketch group | Pins named in code |
|--------------|--------------------|
| Biscuit counter | Pin 8 (toggle). Serial at 9600 baud |
| Switch and interrupt | Pin 2 (switch and INT0). Pins 11, 12, 10, 3 (LEDs) |
| Interlock | Pins 8 and 9 (LEDs). Pin 2 (switch) |
| Timer LEDs | Pin 1 (P4a LED). Pin 3 (p4b LED) |
| Sleep cycles | Pin 5 (5a LED). Pin 6 (5b LED). Built-in LED (Lab Task 3) |
| Traffic light and polled LED | Pins 8, 10, 12 |
| Switch chase | Pins 2 to 7 (LEDs). Pin 8 (switch) |

## Configuration

Environment variables: Not applicable: the sketches read no environment variables. Configuration is in `#define` and `const` lines at the top of each sketch.

## Hosting

Not applicable: the repository runs no service.
