# 10. Quality requirements

## Quality tree

```mermaid
flowchart TD
  Q["Quality"] --> T["Timing accuracy"]
  Q --> P["Low power"]
  Q --> R["Readability"]
  T --> T1["Intervals match comment arithmetic"]
  P --> P1["Sleep cuts current during waits"]
  R --> R1["Pins and times are named"]
  R --> R2["Header states the problem"]
```

## Quality scenarios

| ID | Quality | Stimulus | Environment | Response | Measure |
|----|---------|----------|-------------|----------|---------|
| QS-01 | Timing | Timer1 runs with prescaler 8 and compare value 17499 | Board clock 14 MHz as the comment assumes | Interrupt every 10 ms, counted in `Mid Term/Assisment/1a/1a.ino` | Scope shows 10 ms period on pin 8 (method named in the comment). Not recorded |
| QS-02 | Timing | Timer0 runs with prescaler 1024 and compare value 18, counted 463 times | Board clock 16 MHz | LED toggles every 563 ms in `Mid Term/Assisment/P4a/P4a.ino` | Arithmetic gives 563.008 ms. Board check not recorded |
| QS-03 | Low power | Sleep sketch enters power-down for 2 s | Board on USB, ADC and brown-out detector off | Current drops during sleep (`Mid Term/Assisment/p5b/5b.ino`) | Comment reports 5.7 mA sleeping. Not re-measured here |
| QS-04 | Readability | A reader opens any sketch | Student with the Arduino IDE | Pins are named at the top, and the header explains the problem | 8 of 14 sketches have a problem header (see [section 11](11-risks-and-technical-debt.md)) |
| QS-05 | Reproducibility | A reader wants to run a sketch | Fresh machine with Arduino IDE | Library needed for sleep is named in the comment | Named in `Mid Term/Assisment/p5a/5a.ino`. Version is not pinned |
