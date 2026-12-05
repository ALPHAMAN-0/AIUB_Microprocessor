# 12. Glossary

| Term | Meaning in these docs |
|------|-----------------------|
| AVR | 8-bit microcontroller family used by Arduino Uno-class boards (inferred for this repo) |
| Biscuit packet | Name the sketch comments use for one counted event in the biscuit counter exercise |
| Compare match (CTC) | Timer mode that resets the counter and fires an interrupt when it reaches a set value. CTC stands for Clear Timer on Compare |
| Debounce | Ignoring the short noise that a mechanical switch makes when pressed |
| Falling edge | A change from HIGH to LOW. Used as the press event for active-low switches |
| INT0 | External interrupt on pin 2 of the board |
| Interlock | Logic that stops two states from being active at once. The P3 sketch uses one for green and red |
| ISR | Interrupt service routine. A function that runs on a hardware interrupt |
| LowPower library | Rocket Scream library that wraps the AVR sleep modes in `powerDown` and `idle` calls |
| Power-down | Deepest AVR sleep mode. Only a watchdog, pin change or external reset wakes it |
| Prescaler | Divider on a timer's clock. Sets the tick length, for example 1024 gives 64 microseconds per tick at 16 MHz |
| Proteus | Labcenter Proteus. Simulation software that runs sketches on a virtual board. Project files end in .pdsprj |
| Pull-up | Internal resistor that holds a pin HIGH until a switch pulls it LOW (`INPUT_PULLUP`) |
| PORTB | Register that sets the output level of the port B pins (pins 8 to 13 on Uno-class boards) |
| Sketch | An Arduino program in one .ino file |
| Timer0, Timer1 | Hardware timers on the AVR. Timer0 also drives `millis()` by default |
