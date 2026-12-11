# Banker's Algorithm Simulator

**2108_Group8_PT_Final_Project**

A Python console application that shows how an operating system **avoids deadlock** with the Banker's Algorithm. Load a built-in preset or enter your own processes and resources, run the safety check pass by pass, and test whether a resource request should be granted.

> One file. No external libraries. Python 3.6 or newer.

## Contents

- [Algorithms](#algorithms)
- [Features](#features)
- [How to Run](#how-to-run)
- [Menu](#menu)
- [Sample Run](#sample-run)
- [How It Works](#how-it-works)
- [Presets Included](#presets-included)
- [Testing](#testing)
- [Project Structure](#project-structure)
- [Members](#members)
- [Academic Information](#academic-information)
- [Disclosure of Assistance and Tools](#disclosure-of-assistance-and-tools)

## Algorithms

- **Safety Algorithm** - decides whether the current state is SAFE or UNSAFE and prints a safe sequence.
- **Resource-Request Algorithm** - decides whether a process's request is GRANTED, must WAIT, or is an ERROR.

## Features

- Interactive console menu with input validation (non-integers, negatives, wrong vector lengths, Allocation exceeding Total, Max smaller than Allocation)
- Three built-in sample data sets (Safe 3-resource textbook example, Unsafe 3-resource state, and Safe 4-resource state)
- Manual input for up to 20 processes and 10 resource types (labeled `A`, `B`, `C`, ...)
- Automatic **Need** and **Available** calculation with formatted side-by-side tables
- Pass-by-pass **safety trace** (`Work`, `Need <= Work` checks, and `Finish` flags after every process) and the safe sequence
- Request check with a tentative state preview and automatic **rollback** when unsafe

## How to Run

1. Install Python 3 (Python 3.6 or newer).
2. Download or clone this repository.
3. Open a terminal in the project folder and run:

```
python BANKERS_ALGO-GROUP-8.py
```

*(On some systems, use `python3 BANKERS_ALGO-GROUP-8.py`.)*

In an IDE (VS Code, PyCharm, IDLE), open `BANKERS_ALGO-GROUP-8.py` and run the file.

The full instructions are in [USER_GUIDE.md](USER_GUIDE.md).

## Menu

| Option | What it does |
|---|---|
| 1 | Enter new system state (processes, resource types, Total, Allocation, Max) |
| 2 | Load sample data set (3 built-in presets) |
| 3 | Show system state (Total, Allocation, Max, Need, Available) |
| 4 | Run Safety Algorithm with a step-by-step trace |
| 5 | Resource Request (GRANT / WAIT / ERROR) |
| 6 | Exit |

## Sample Run

Loading Preset 1 (`Textbook example (5 processes, 3 resources) - SAFE`) via option 2 or viewing the tables via option 3:

```
================================================================
 CURRENT SYSTEM STATE
================================================================
Processes: 5    Resource types: 3 (A, B, C)

Total         A    B    C
             10    5    7

Process  | Allocation |    Max     |    Need   
         |   A   B   C |   A   B   C |   A   B   C
---------------------------------------------------
P0       |   0   1   0 |   7   5   3 |   7   4   3
P1       |   2   0   0 |   3   2   2 |   1   2   2
P2       |   3   0   2 |   9   0   2 |   6   0   0
P3       |   2   1   1 |   2   2   2 |   0   1   1
P4       |   0   0   2 |   4   3   3 |   4   3   1

Need = Max - Allocation
Available = Total - column sums of Allocation
  Column sums of Allocation = [7 2 5]
Available     A    B    C
              3    3    2
```

Running the Safety Algorithm (option 4):

```
----------------------------------------------------------------
 STEP-BY-STEP TRACE
----------------------------------------------------------------
Step 1: Work = Available = [3 3 2]
        Finish = P0=F P1=F P2=F P3=F P4=F

--- Pass 1 ---
P0: Need [7 4 3] <= Work [3 3 2] ?  NO
    P0 must wait (not enough resources)
P1: Need [1 2 2] <= Work [3 3 2] ?  YES
    Work = [3 3 2] + Allocation [2 0 0] = [5 3 2]
    Finish[P1] = True  ->  P0=F P1=T P2=F P3=F P4=F
P2: Need [6 0 0] <= Work [5 3 2] ?  NO
    P2 must wait (not enough resources)
P3: Need [0 1 1] <= Work [5 3 2] ?  YES
    Work = [5 3 2] + Allocation [2 1 1] = [7 4 3]
    Finish[P3] = True  ->  P0=F P1=T P2=F P3=T P4=F
P4: Need [4 3 1] <= Work [7 4 3] ?  YES
    Work = [7 4 3] + Allocation [0 0 2] = [7 4 5]
    Finish[P4] = True  ->  P0=F P1=T P2=F P3=T P4=T

--- Pass 2 ---
P0: Need [7 4 3] <= Work [7 4 5] ?  YES
    Work = [7 4 5] + Allocation [0 1 0] = [7 5 5]
    Finish[P0] = True  ->  P0=T P1=T P2=F P3=T P4=T
P2: Need [6 0 0] <= Work [7 5 5] ?  YES
    Work = [7 5 5] + Allocation [3 0 2] = [10 5 7]
    Finish[P2] = True  ->  P0=T P1=T P2=T P3=T P4=T

Final Finish flags: P0=T P1=T P2=T P3=T P4=T
----------------------------------------------------------------
 RESULT: SAFE STATE
 Safe sequence: < P1, P3, P4, P0, P2 >
----------------------------------------------------------------
```

Resource request (option 5): `P1` requests `1 0 2`:

```
----------------------------------------------------------------
 P1 requests [1 0 2]
----------------------------------------------------------------
Check 1: Request [1 0 2] <= Need(P1) [1 2 2] ?  YES
Check 2: Request [1 0 2] <= Available [3 3 2] ?  YES

Step 3: Tentative state (pretend the request is granted)
  Available  = Available - Request = [2 3 0]
  Allocation(P1) = Allocation + Request = [3 0 2]
  Need(P1)       = Need - Request = [0 2 0]

Process  | Allocation |    Max     |    Need   
         |   A   B   C |   A   B   C |   A   B   C
---------------------------------------------------
P0       |   0   1   0 |   7   5   3 |   7   4   3
P1       |   3   0   2 |   3   2   2 |   0   2   0
P2       |   3   0   2 |   9   0   2 |   6   0   0
P3       |   2   1   1 |   2   2   2 |   0   1   1
P4       |   0   0   2 |   4   3   3 |   4   3   1

Step 4: Run the safety algorithm on the tentative state
...
----------------------------------------------------------------
 RESULT: SAFE STATE
 Safe sequence: < P1, P3, P4, P0, P2 >
----------------------------------------------------------------

 DECISION: GRANT
 Tentative state is SAFE. Request is granted.
----------------------------------------------------------------
 The system state has been UPDATED with this allocation.
```

When granting would lead to an unsafe state, the request is not granted and nothing changes:

```
 DECISION: WAIT
 Tentative state is UNSAFE. Request is not granted; state is rolled back and the process must wait.
----------------------------------------------------------------
 The system state was NOT changed.
```

## How It Works

| Term | Formula / meaning |
|---|---|
| Need | `Max - Allocation` |
| Available | `Total - column sums of Allocation` |
| Work | Free resources during the safety check; starts as Available |
| Safe state | Every process can finish in some order |

**Safety algorithm**

1. `Work = Available`, `Finish[i] = False` for all processes.
2. Scan passes for an unfinished process with `Need <= Work`.
3. It finishes: `Work = Work + Allocation`, `Finish[i] = true`.
4. Repeat passes until all finish (**SAFE**) or a full pass finishes no process (**UNSAFE**).

**Resource-request algorithm**

1. If `Request > Need` then **ERROR** (the process exceeded its maximum claim).
2. If `Request > Available` then **WAIT** (resources are not free right now).
3. Build the tentative state: `Available -= Request`, `Allocation += Request`, `Need -= Request`.
4. Run the safety algorithm on the tentative state.
5. Safe: **GRANT** (commit state). Unsafe: **WAIT** and the old state is restored.

## Presets Included

1. **Textbook example (5 processes, 3 resources) - SAFE** — Standard 5-process, 3-resource (`A, B, C`) system with `Total = [10, 5, 7]`.
2. **Unsafe state (5 processes, 3 resources) - UNSAFE** — Demonstrates deadlock detection where no safe sequence exists.
3. **4 resource types (5 processes, 4 resources) - SAFE** — 5-process, 4-resource (`A, B, C, D`) system with `Total = [3, 14, 12, 12]`.

## Testing

Eleven test cases cover a safe state, GRANT, unsafe WAIT with rollback, ERROR, WAIT for unavailable resources, invalid matrix validation, typing mistakes, a custom unsafe system, the blocked menu, an unsafe preset, and a 4-resource preset. Each lists the input, the expected result, and the captured output. See [TESTING_EVIDENCE.md](TESTING_EVIDENCE.md).

## Project Structure

```
BANKERS_ALGO-GROUP-8.py   the whole program
README.md                 this file
TESTING_EVIDENCE.md       test cases with expected and actual results
USER_GUIDE.md             how to run, what to type, how to read the output
```

## Members

- Hidalgo, Pershey Ranzel Jamina M.
- Bathan, Emmanuel
- Abante, Ser James
- Guizzagan, Christian

## Academic Information

**Course:** PT 101 - Platform Technologies  
**Section:** BSIT-2108  
**Institution:** Batangas State University - Alangilan Campus  
**Academic Year:** 2026-2027

## Disclosure of Assistance and Tools

This program was written with the help of an AI assistant (Claude, by Anthropic), which enhanced the code and comments. The group reviewed, ran and tested the program and is responsible for understanding and explaining it. The algorithms follow the instructor-assigned topic (Banker's Algorithm).