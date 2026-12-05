# 7. Deployment view

The repository is not deployed. Its sketches are built and run on a board by hand. No build script, container, hosting target or CI workflow exists. The deployment diagram is [C4 Deployment](../03-c4-model/05-deployment.md).

## Build and upload (inferred from file types and comments)

1. Open one sketch in the Arduino IDE. For example `Mid Term/Assisment/P3/P3.ino`.
2. For sketches that include `LowPower.h`, install the Rocket Scream "Low-Power" library from the Library Manager. These are `Mid Term/Assisment/p5a/5a.ino`, `Mid Term/Assisment/p5b/5b.ino`, `Mid Term/Lab Task 3/Code2/code1/code1.ino` and `Mid Term/Lab Task 3/Code2/code3/code3.ino`.
3. Compile and upload to an AVR board. The Lab 1 handout names an Uno R3 or a Mega 2560. The repository does not name the board for each sketch.

Each sketch is compiled and uploaded on its own. Nothing else is needed.

## Simulation

Proteus project files sit at the lab folder level, next to the code folders. One example is `Mid Term/Lab Task 2/code1Simulation.pdsprj`. Open the project in Proteus, then run the matching sketch on the virtual board. Some workspace file names in these folders contain personal data (see [section 11](11-risks-and-technical-debt.md), RK-12).

## Environments

| Environment | How it is reached |
|-------------|-------------------|
| Local (development) | Arduino IDE on a computer, with the board on USB |
| Simulation | Proteus project next to the lab code |
| Production | Not applicable: the sketches are not deployed. Each board runs the sketch that was last uploaded |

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

Table of configuration. Names come from the code; the sketches read no environment variables.

| Environment variable | Purpose | Required |
|----------------------|---------|----------|
| Not applicable | The sketches read no environment variables | Not applicable |

Configuration is in `#define` and `const` lines at the top of each sketch. Changes to a pin or a time are made in the source before upload.

## Hosting

Not applicable: the repository runs no service.

**Evidence:** `Mid Term/Assisment/P3/P3.ino`, `Mid Term/Assisment/p5a/5a.ino`, `Mid Term/Assisment/p5b/5b.ino`, `Mid Term/Lab Task 3/Code2/code1/code1.ino`, `Mid Term/Lab Task 2/code1Simulation.pdsprj`, `Mid Term/Lab Task 1/LAB 1.pdf`
