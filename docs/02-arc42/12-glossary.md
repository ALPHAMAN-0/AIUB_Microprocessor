# 12. Glossary

Terms in alphabetical order.

| Term | Definition |
|------|------------|
| ADR | Architecture Decision Record. One numbered file per significant decision |
| arc42 | Template of 12 sections for describing a software architecture |
| AVR | 8-bit microcontroller family used by Arduino Uno-class boards (inferred for this repository) |
| Biscuit counter | The name of the counting exercise (1a and 1b) in the sketch comments. Each counted event is one "packet" |
| C4 model | Set of architecture diagrams at four zoom levels (context, container, component, code) plus deployment |
| Compare match (CTC) | Timer mode that resets the counter and fires an interrupt when it reaches a set value. CTC stands for Clear Timer on Compare |
| Debounce | Ignoring the short noise that a mechanical switch makes when pressed |
| Falling edge | A change from HIGH to LOW. Used as the press event for active-low switches |
| INT0 | External interrupt on pin 2 of Uno-class boards |
| Interlock | Logic that stops two states from being active at once. The P3 sketch uses one for green and red |
| ISR | Interrupt service routine. A function that runs on a hardware interrupt |
| LowPower library | Rocket Scream library that wraps the AVR sleep modes in `powerDown` and `idle` calls |
| MADR | Markdown Architectural Decision Records, the ADR format used in `docs/04-adr/` |
| Power-down | Deepest AVR sleep mode. Only a watchdog, pin change or external reset wakes it |
| Prescaler | Divider on a timer's clock. Sets the tick length. For example, 1024 gives 64 microseconds per tick at 16 MHz |
| Proteus | Labcenter Proteus. Simulation software that runs sketches on a virtual board. Project files end in `.pdsprj` |
| Pull-up | Internal resistor that holds a pin HIGH until a switch pulls it LOW (`INPUT_PULLUP`) |
| PORTB | Register that sets the output level of the port B pins (pins 8 to 13 on Uno-class boards) |
| RTM | Requirements traceability matrix. Maps each requirement to design, code and tests |
| Sketch | An Arduino program in one `.ino` file |
| Timer0, Timer1 | Hardware timers on the AVR. Timer0 also drives `millis()` by default |
