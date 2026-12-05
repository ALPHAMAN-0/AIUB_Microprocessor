# C4 Level 3: Component, inside the Assessment Sketches

This diagram zooms into the Assessment Sketches container. The nine programs are standalone, so each component is one sketch or a pair of sketches with the same pattern. The Lab Task 2 and Lab Task 3 sketches are too small to need a component diagram: each is one `setup` and one `loop`, with at most one interrupt routine.

## Assessment Sketches

```mermaid
flowchart TB
    board["<b>AVR Board</b><br/>[External System]"]
    lowpower["<b>LowPower Library</b><br/>[External System]"]
    subgraph assessBoundary ["Assessment Sketches [Container: Arduino C and C++]"]
        counter["<b>Timer1 Packet Counter</b><br/>[Component: Timer1 CTC ISR]<br/>Counts 10 ms and 566 ms windows (1a, 1b)"]
        debounce["<b>Software Debounce</b><br/>[Component: millis polling]<br/>Waits 40 ms after a switch change (2b)"]
        interlock["<b>Lab Interlock</b><br/>[Component: loop and digitalWrite]<br/>Toggles safe and hazard state on each press (P3)"]
        blink0["<b>Timer0 LED Blink</b><br/>[Component: Timer0 CTC ISR]<br/>Toggles pin 1 every 563 ms (P4a)"]
        blink1["<b>Timer1 and INT0 Blink</b><br/>[Component: Timer1 ISR and INT0 ISR]<br/>Toggles pin 3 every 542 ms and pins 10 and 11 on press (p4b)"]
        int0["<b>INT0 Toggle</b><br/>[Component: attachInterrupt]<br/>Toggles pins 12 and 11 on each falling edge (p4c)"]
        sleep["<b>Power-Down Cycle</b><br/>[Component: loop with LowPower calls]<br/>Blinks a red LED, then sleeps (5a, 5b)"]
    end

    counter -->|"Writes packet count to<br/>[Serial 9600 baud]"| board
    counter -->|"Toggles pin 8 using<br/>[PORTB register]"| board
    debounce -->|"Reads switch and drives LED using<br/>[digitalRead and digitalWrite]"| board
    interlock -->|"Drives green and red LEDs using<br/>[digitalWrite]"| board
    blink0 -->|"Drives pin 1 LED using<br/>[digitalWrite]"| board
    blink1 -->|"Drives LEDs using<br/>[digitalWrite and INT0]"| board
    int0 -->|"Toggles LEDs using<br/>[PORTB register]"| board
    sleep -->|"Turns LED on and off, then sleeps using<br/>[LowPower.powerDown and idle]"| lowpower

    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class board,lowpower c4external
    class counter,debounce,interlock,blink0,blink1,int0,sleep c4component
    style assessBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Timer1 Packet Counter | Component | Timer1 CTC interrupt | Counts 10 ms ticks (1a) and 283 ticks of 2 ms (1b) | `Mid Term/Assisment/1a/1a.ino`, `Mid Term/Assisment/1b/1b.ino` |
| Software Debounce | Component | `millis()` polling | 40 ms debounce of the pin 2 switch | `Mid Term/Assisment/2b/2b.ino` |
| Lab Interlock | Component | `loop` and `digitalWrite` | Keeps green and red mutually exclusive | `Mid Term/Assisment/P3/P3.ino` |
| Timer0 LED Blink | Component | Timer0 CTC interrupt | 463 interrupts of 1.216 ms, about 563 ms per toggle | `Mid Term/Assisment/P4a/P4a.ino` |
| Timer1 and INT0 Blink | Component | Timer1 ISR and INT0 ISR | 542 ms toggle of pin 3 and press toggle of pins 10 and 11 | `Mid Term/Assisment/p4b/p4b.ino` |
| INT0 Toggle | Component | `attachInterrupt` | Falling edge on pin 2 toggles pins 12 and 11 | `Mid Term/Assisment/p4c/p4c.ino` |
| Power-Down Cycle | Component | `LowPower.powerDown` and `LowPower.idle` | Red LED cycle on pin 5 (5a) and pin 6 with sleep (5b) | `Mid Term/Assisment/p5a/5a.ino`, `Mid Term/Assisment/p5b/5b.ino` |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Timer1 Packet Counter | AVR Board | Writes count to Serial and toggles pin 8 | Serial 9600 baud, PORTB |
| Software Debounce | AVR Board | Reads pin 2 and drives pin 11 | Digital I/O |
| Lab Interlock | AVR Board | Drives pins 8 and 9 | Digital I/O |
| Timer0 LED Blink | AVR Board | Drives pin 1 | Digital I/O |
| Timer1 and INT0 Blink | AVR Board | Drives pins 3, 10 and 11, reads pin 2 | Digital I/O, INT0 |
| INT0 Toggle | AVR Board | Drives pins 11 and 12, reads pin 2 | PORTB, INT0 |
| Power-Down Cycle | LowPower Library | Calls sleep functions | `LowPower.h` |

The interlock and the debounce both read pin 2 but in different sketches. They never run on the same board.

**Evidence:** `Mid Term/Assisment/1a/1a.ino`, `Mid Term/Assisment/2b/2b.ino`, `Mid Term/Assisment/P3/P3.ino`, `Mid Term/Assisment/P4a/P4a.ino`, `Mid Term/Assisment/p4b/p4b.ino`, `Mid Term/Assisment/p4c/p4c.ino`, `Mid Term/Assisment/p5a/5a.ino`, `Mid Term/Assisment/p5b/5b.ino`

No component diagram for Lab Task 2 Sketches: two small programs, each one `setup` and one `loop`, with a shared polling helper copied into each (see [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md)).

No component diagram for Lab Task 3 Sketches: three small programs. The two sleep blinks are identical and the switch chase is one `loop`.

No component diagram for Proteus Simulation Projects: a data store, not code.
