# 6. Runtime view

Four scenarios show how the main sketches run. Each one comes from the code in the named file.

## Scenario 1: biscuit counter, 10 ms tick (part a)

Source: `Mid Term/Assisment/1a/1a.ino`

```mermaid
sequenceDiagram
  participant Timer1
  participant ISR
  participant Loop
  participant Serial
  Timer1->>ISR: compare match every 17500 ticks at prescaler 8
  ISR->>ISR: add 1 to packet count and toggle pin 8
  Loop->>Serial: print packet count
  Loop->>Loop: wait 1000 ms
```

The interrupt does the counting. The loop only reads the count and prints it. The loop reads a 32-bit counter without disabling interrupts (see [section 11](11-risks-and-technical-debt.md), RK-03).

## Scenario 2: interlock press (assessment P3)

Source: `Mid Term/Assisment/P3/P3.ino`

```mermaid
sequenceDiagram
  participant Switch
  participant Loop
  participant Lights
  Switch->>Loop: pin 2 reads LOW
  Loop->>Loop: check falling edge against last state
  Loop->>Lights: flip lab state
  Lights->>Lights: update green pin 8 and red pin 9 in one function
  Loop->>Loop: save current state for next pass
```

The loop runs without blocking. A press is seen on the falling edge. The switch is assumed to be debounced in hardware, as the code comment says. The code updates the two pins with two `digitalWrite` calls in one function, so they are never driven by different states.

## Scenario 3: power-down cycle (part b)

Source: `Mid Term/Assisment/p5b/5b.ino`

```mermaid
sequenceDiagram
  participant Loop
  participant RedLED
  participant LowPower
  Loop->>RedLED: set HIGH
  Loop->>Loop: delay 12567 ms
  Loop->>RedLED: set LOW
  Loop->>Loop: delay 4537 ms
  Loop->>LowPower: idle for 8 s
  Loop->>LowPower: power-down for 2 s
```

The LED is on for 12.567 s and off for 4.537 s. The board then sleeps for 10 s in total. The loop repeats.

## Scenario 4: traffic light (Lab Task 2, code2)

Source: `Mid Term/Lab Task 2/Code/code2/code2.ino`

```mermaid
sequenceDiagram
  participant Loop
  participant Timer0
  participant Pins
  Loop->>Pins: set green HIGH
  Loop->>Timer0: poll counter until 3000 ms of about 1 ms steps
  Loop->>Pins: set green LOW
  Loop->>Pins: blink yellow four times at 0.5 s
  Loop->>Pins: set red HIGH
  Loop->>Timer0: poll counter until 6000 ms of about 1 ms steps
  Loop->>Pins: set red LOW
```

The `delay_timer` helper waits in a polling loop on Timer0. It does not use interrupts. Each step is about 0.96 ms (15 counter ticks of 64 µs at prescaler 1024 and 16 MHz), so the times are approximate.

**Evidence:** `Mid Term/Assisment/1a/1a.ino`, `Mid Term/Assisment/P3/P3.ino`, `Mid Term/Assisment/p5b/5b.ino`, `Mid Term/Lab Task 2/Code/code2/code2.ino`
