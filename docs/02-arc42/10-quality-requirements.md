# 10. Quality requirements

The quality goals from [section 1](01-introduction-and-goals.md) become scenarios here. Each scenario is source, stimulus, environment and response, with a measure only where the repository states one.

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

| ID | Quality | Stimulus | Environment | Response | Measure | Related requirement |
|----|---------|----------|-------------|----------|---------|---------------------|
| QS-01 | Timing | Timer1 runs with prescaler 8 and compare value 17499 | Board clock 14 MHz as the comment assumes | Interrupt every 10 ms, counted in `Mid Term/Assisment/1a/1a.ino` | Arithmetic gives 10 ms. A scope check is named in the comment but not recorded | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-02 | Timing | Timer0 runs with prescaler 1024 and compare value 18, counted 463 times | Board clock 16 MHz | LED toggles about every 563 ms in `Mid Term/Assisment/P4a/P4a.ino` | Arithmetic gives 563.008 ms. Board check not recorded | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-03 | Low power | Sleep sketch enters power-down for 2 s | Board on USB, ADC and brown-out detector off | Current drops during sleep (`Mid Term/Assisment/p5b/5b.ino`) | Comment reports 5.7 mA sleeping. Not re-measured here | NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-04 | Readability | A reader opens any sketch | Student with the Arduino IDE | Pins are named at the top, and the header explains the problem | 8 of 14 sketches have a problem header (see [section 11](11-risks-and-technical-debt.md)) | NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-05 | Reproducibility | A reader wants to run a sketch | Fresh machine with Arduino IDE | Library needed for sleep is named in the comment | Named in `Mid Term/Assisment/p5a/5a.ino`. Version is not pinned. Target not defined | None in the RTM |

**Evidence:** `Mid Term/Assisment/1a/1a.ino`, `Mid Term/Assisment/P4a/P4a.ino`, `Mid Term/Assisment/p5b/5b.ino`, `Mid Term/Assisment/p5a/5a.ino`
