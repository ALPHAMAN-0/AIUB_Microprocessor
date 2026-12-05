# 1. Introduction and goals

## Purpose

The repository stores the Arduino sketches written for a microprocessor course unit. They sit in the `Mid Term/` folder. Each sketch solves one lab task or one assessment problem. The sketch header comments name the problem they answer.

## Scope

In scope: the 14 `.ino` sketches and the folder layout that holds them.

Present but not documented here: lab handout PDFs, lecture slides (`Mid Term/Slids/`), Proteus project files (.pdsprj) and their backup and workspace files. The Proteus files are mentioned only where they affect how a sketch is run.

## Key features

The sketches fall into four groups. Each group shows one idea from the course.

| Group | What it shows | Sketches |
|-------|---------------|----------|
| Timer counting | Exact periods from Timer1 compare-match interrupts | `Mid Term/Assisment/1a/1a.ino`, `Mid Term/Assisment/1b/1b.ino` |
| Switch input and interrupts | Debounce, interlock logic, INT0 external interrupt | `Mid Term/Assisment/2b/2b.ino`, `Mid Term/Assisment/P3/P3.ino`, `Mid Term/Assisment/p4c/p4c.ino` |
| Timed LED sequences | Timer0 and Timer1 LED blinks, traffic light, LED chase | `Mid Term/Assisment/P4a/P4a.ino`, `Mid Term/Assisment/p4b/p4b.ino`, `Mid Term/Lab Task 2/Code/code1/code1.ino`, `Mid Term/Lab Task 2/Code/code2/code2.ino`, `Mid Term/Lab Task 3/Code2/Code2/Code2.ino` |
| Sleep and power saving | Power-down and idle sleep cycles with the LowPower library | `Mid Term/Assisment/p5a/5a.ino`, `Mid Term/Assisment/p5b/5b.ino`, `Mid Term/Lab Task 3/Code2/code1/code1.ino`, `Mid Term/Lab Task 3/Code2/code3/code3.ino` |

## Quality goals

1. **Timing correctness.** Intervals match the arithmetic written in the sketch comments (for example 10 ms, 566 ms, 542 ms, 563 ms).
2. **Low power.** Sleep sketches reduce power use during waits. The comments give measured values.
3. **Readability for a student.** Pins and times are named constants. Comments explain the timer arithmetic.

These goals come from the code and comments (inferred). The repository has no written quality statement.

## Stakeholders

| Role | Interest | Source |
|------|----------|--------|
| Course instructor | Checks that each sketch meets its problem statement | Inferred: the sketches cite "problem" statements and a `Mid Term/Assisment/` folder |
| Student author | Writes, simulates and uploads the sketches | Inferred from folder and file names |
| Repository reviewer | Reads the public repository and its docs | Inferred from the public repository setting in the task |
