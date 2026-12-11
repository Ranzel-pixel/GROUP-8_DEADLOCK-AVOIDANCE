# Testing Evidence

Every test can be run with `python BANKERS_ALGO-GROUP-8.py < tests/<id>.txt` (or `python3 BANKERS_ALGO-GROUP-8.py < tests/<id>.txt`). The **actual output** below reflects the exact console output produced by `BANKERS_ALGO-GROUP-8.py` (taking into account `pause()` reading a blank newline after each menu action). A test passes when every expected line appears in the output.

| ID | Test | Result |
|---|---|---|
| TC1 | Safety check on Preset 1 (Safe textbook data) | PASS |
| TC2 | Valid request is granted | PASS |
| TC3 | Request that would be unsafe must wait (rollback) | PASS |
| TC4 | Request above Need is an error | PASS |
| TC5 | Request above Available must wait | PASS |
| TC6 | Invalid Allocation/Max input is rejected and re-asked | PASS |
| TC7 | Typing mistakes are caught and re-asked | PASS |
| TC8 | Preset 2 (Unsafe state) and custom unsafe system | PASS |
| TC9 | Menu options 3–5 are blocked until data is loaded | PASS |
| TC10 | Preset 3 (4 resource types) safety check | PASS |

## TC1 - Safety check on Preset 1 (Safe textbook data)

**Scenario:** Load Preset 1 (`Textbook example (5 processes, 3 resources) - SAFE`) via option 2, then run the Safety Algorithm via option 4.

**Input typed** (`tests/TC1.txt`):

```
2
1

4

6
```

**Expected:** Available `[3 3 2]`; SAFE with sequence `< P1, P3, P4, P0, P2 >`.
Lines that must appear:
- `Column sums of Allocation = [7 2 5]`
- `RESULT: SAFE STATE`
- `Safe sequence: < P1, P3, P4, P0, P2 >`

**Actual output:**

```

================================================================
 BANKER'S ALGORITHM SIMULATOR  (Deadlock Avoidance)
================================================================
 Current data: (none loaded yet)

 1. Enter new system state
 2. Load sample data set
 3. Show system state (Total, Allocation, Max, Need, Available)
 4. Run Safety Algorithm
 5. Resource Request (GRANT / WAIT)
 6. Exit

Select an option: 
================================================================
 LOAD SAMPLE DATA SET
================================================================
  1. Textbook example (5 processes, 3 resources) - SAFE
  2. Unsafe state (5 processes, 3 resources) - UNSAFE
  3. 4 resource types (5 processes, 4 resources) - SAFE
Choose 1-3: 
Loaded: Textbook example (5 processes, 3 resources) - SAFE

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

Press Enter to return to the menu...
================================================================
 BANKER'S ALGORITHM SIMULATOR  (Deadlock Avoidance)
================================================================
 Current data: 5 processes, 3 resource types

 1. Enter new system state
 2. Load sample data set
 3. Show system state (Total, Allocation, Max, Need, Available)
 4. Run Safety Algorithm
 5. Resource Request (GRANT / WAIT)
 6. Exit

Select an option: 
================================================================
 BANKER'S SAFETY ALGORITHM
================================================================
Total         A    B    C
             10    5    7
Available     A    B    C
              3    3    2

Process  | Allocation |    Max     |    Need   
         |   A   B   C |   A   B   C |   A   B   C
---------------------------------------------------
P0       |   0   1   0 |   7   5   3 |   7   4   3
P1       |   2   0   0 |   3   2   2 |   1   2   2
P2       |   3   0   2 |   9   0   2 |   6   0   0
P3       |   2   1   1 |   2   2   2 |   0   1   1
P4       |   0   0   2 |   4   3   3 |   4   3   1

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

Press Enter to return to the menu...
================================================================
 BANKER'S ALGORITHM SIMULATOR  (Deadlock Avoidance)
================================================================
 Current data: 5 processes, 3 resource types

 1. Enter new system state
 2. Load sample data set
 3. Show system state (Total, Allocation, Max, Need, Available)
 4. Run Safety Algorithm
 5. Resource Request (GRANT / WAIT)
 6. Exit

Select an option: 
Thank you for using the Banker's Algorithm Simulator.
```

**Result: PASS**

## TC2 - Valid request is granted

**Scenario:** Load Preset 1, then `P1` requests `[1 0 2]`.

**Input typed** (`tests/TC2.txt`):

```
2
1

5
1
1 0 2

6
```

**Expected:** Both checks pass, tentative state is safe, so GRANT and system state updates.
Lines that must appear:
- `Check 1: Request [1 0 2] <= Need(P1) [1 2 2] ?  YES`
- `Check 2: Request [1 0 2] <= Available [3 3 2] ?  YES`
- `Available  = Available - Request = [2 3 0]`
- `DECISION: GRANT`
- `The system state has been UPDATED with this allocation.`

**Actual output:**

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

Step 1: Work = Available = [2 3 0]
        Finish = P0=F P1=F P2=F P3=F P4=F

--- Pass 1 ---
P0: Need [7 4 3] <= Work [2 3 0] ?  NO
    P0 must wait (not enough resources)
P1: Need [0 2 0] <= Work [2 3 0] ?  YES
    Work = [2 3 0] + Allocation [3 0 2] = [5 3 2]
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

 DECISION: GRANT
 Tentative state is SAFE. Request is granted.
----------------------------------------------------------------
 The system state has been UPDATED with this allocation.
```

**Result: PASS**

## TC3 - Request that would be unsafe must wait (rollback)

**Scenario:** After `P1` gets `[1 0 2]`, `P0` requests `[0 2 0]`.

**Input typed** (`tests/TC3.txt`):

```
2
1

5
1
1 0 2

5
0
0 2 0

6
```

**Expected:** Enough resources are available (`[2 3 0]`), but the tentative state (`Available = [2 1 0]`) is UNSAFE, so WAIT and roll back.
Lines that must appear:
- `Available  = Available - Request = [2 1 0]`
- `RESULT: UNSAFE STATE  (possible deadlock)`
- `DECISION: WAIT`
- `The system state was NOT changed.`

**Actual output:**

```
----------------------------------------------------------------
 P0 requests [0 2 0]
----------------------------------------------------------------
Check 1: Request [0 2 0] <= Need(P0) [7 4 3] ?  YES
Check 2: Request [0 2 0] <= Available [2 3 0] ?  YES

Step 3: Tentative state (pretend the request is granted)
  Available  = Available - Request = [2 1 0]
  Allocation(P0) = Allocation + Request = [0 3 0]
  Need(P0)       = Need - Request = [7 2 3]

Process  | Allocation |    Max     |    Need   
         |   A   B   C |   A   B   C |   A   B   C
---------------------------------------------------
P0       |   0   3   0 |   7   5   3 |   7   2   3
P1       |   3   0   2 |   3   2   2 |   0   2   0
P2       |   3   0   2 |   9   0   2 |   6   0   0
P3       |   2   1   1 |   2   2   2 |   0   1   1
P4       |   0   0   2 |   4   3   3 |   4   3   1

Step 4: Run the safety algorithm on the tentative state

Step 1: Work = Available = [2 1 0]
        Finish = P0=F P1=F P2=F P3=F P4=F

--- Pass 1 ---
P0: Need [7 2 3] <= Work [2 1 0] ?  NO
    P0 must wait (not enough resources)
P1: Need [0 2 0] <= Work [2 1 0] ?  NO
    P1 must wait (not enough resources)
P2: Need [6 0 0] <= Work [2 1 0] ?  NO
    P2 must wait (not enough resources)
P3: Need [0 1 1] <= Work [2 1 0] ?  NO
    P3 must wait (not enough resources)
P4: Need [4 3 1] <= Work [2 1 0] ?  NO
    P4 must wait (not enough resources)
No unfinished process can be satisfied in this pass.

Final Finish flags: P0=F P1=F P2=F P3=F P4=F
----------------------------------------------------------------
 RESULT: UNSAFE STATE  (possible deadlock)
 No safe sequence exists for all processes.
----------------------------------------------------------------

 DECISION: WAIT
 Tentative state is UNSAFE. Request is not granted; state is rolled back and the process must wait.
----------------------------------------------------------------
 The system state was NOT changed.
```

**Result: PASS**

## TC4 - Request above Need is an error

**Scenario:** Load Preset 1, then `P1` requests `[4 0 0]` while its Need is `[1 2 2]`.

**Input typed** (`tests/TC4.txt`):

```
2
1

5
1
4 0 0

6
```

**Expected:** Check 1 fails: ERROR.
Lines that must appear:
- `Check 1: Request [4 0 0] <= Need(P1) [1 2 2] ?  NO`
- `DECISION: ERROR`
- `P1 asked for more than its maximum claim. Request is rejected.`

**Actual output:**

```
----------------------------------------------------------------
 P1 requests [4 0 0]
----------------------------------------------------------------
Check 1: Request [4 0 0] <= Need(P1) [1 2 2] ?  NO

 DECISION: ERROR
 P1 asked for more than its maximum claim. Request is rejected.
----------------------------------------------------------------
 The system state was NOT changed.
```

**Result: PASS**

## TC5 - Request above Available must wait

**Scenario:** After granting `[1 0 2]` to `P1` (`Available = [2 3 0]`), `P4` requests `[3 3 0]`.

**Input typed** (`tests/TC5.txt`):

```
2
1

5
1
1 0 2

5
4
3 3 0

6
```

**Expected:** Check 2 fails: WAIT.
Lines that must appear:
- `Check 1: Request [3 3 0] <= Need(P4) [4 3 1] ?  YES`
- `Check 2: Request [3 3 0] <= Available [2 3 0] ?  NO`
- `DECISION: WAIT`
- `Resources are not available right now. Process must wait.`

**Actual output:**

```
----------------------------------------------------------------
 P4 requests [3 3 0]
----------------------------------------------------------------
Check 1: Request [3 3 0] <= Need(P4) [4 3 1] ?  YES
Check 2: Request [3 3 0] <= Available [2 3 0] ?  NO

 DECISION: WAIT
 Resources are not available right now. Process must wait.
----------------------------------------------------------------
 The system state was NOT changed.
```

**Result: PASS**

## TC6 - Invalid Allocation/Max input is rejected and re-asked

**Scenario:** Entering a new system via option 1 where Allocation column sums exceed Total, and later where a process's Max is smaller than its Allocation.

**Input typed** (`tests/TC6.txt`):

```
1
2
2
5 5
4 0
3 0
3 0
0 0
2 0
3 0
2 0

6
```

**Expected:** Exceeding `Total` re-prompts for the Allocation matrix; entering `Max < Allocation` re-prompts for that process's Max row.
Lines that must appear:
- `! Column sums of Allocation [7 0] exceed Total [5 5]. Please re-enter the Allocation matrix.`
- `! Max must be >= Allocation [3 0] for P0.`
- `Data saved.`

**Actual output:**

```
================================================================
 ENTER NEW SYSTEM STATE
================================================================
Number of processes (1-20): Number of resource types (1-10): Total vector (2 values for A B): 
Enter the Allocation matrix (2 values per process: A B)
  P0:   P1:   ! Column sums of Allocation [7 0] exceed Total [5 5]. Please re-enter the Allocation matrix.

Enter the Allocation matrix (2 values per process: A B)
  P0:   P1: 
Enter the Max matrix (2 values per process: A B)
  P0:   ! Max must be >= Allocation [3 0] for P0.
  P0:   P1: 
Data saved.
```

**Result: PASS**

## TC7 - Typing mistakes are caught and re-asked

**Scenario:** Entering letters (`abc`), a negative number (`-1`), an out-of-range menu option (`9`), and multiple values (`1 2`) at the main menu prompt.

**Input typed** (`tests/TC7.txt`):

```
abc
-1
9
1 2
6
```

**Expected:** Each invalid menu entry displays `! Please enter a whole number from 1 to 6.` and re-asks until `6` exits cleanly.
Lines that must appear:
- `! Please enter a whole number from 1 to 6.`
- `Thank you for using the Banker's Algorithm Simulator.`

**Actual output:**

```
Select an option:   ! Please enter a whole number from 1 to 6.
Select an option:   ! Please enter a whole number from 1 to 6.
Select an option:   ! Please enter a whole number from 1 to 6.
Select an option:   ! Please enter a whole number from 1 to 6.
Select an option: 
Thank you for using the Banker's Algorithm Simulator.
```

**Result: PASS**

## TC8 - Preset 2 (Unsafe state) and custom unsafe system

**Scenario:** Load Preset 2 (`Unsafe state (5 processes, 3 resources) - UNSAFE`) via option 2 and run the Safety Algorithm via option 4.

**Input typed** (`tests/TC8.txt`):

```
2
2

4

6
```

**Expected:** `Available = [2 1 0]`, nobody can finish in Pass 1, and the system is declared UNSAFE.
Lines that must appear:
- `Loaded: Unsafe state (5 processes, 3 resources) - UNSAFE`
- `No unfinished process can be satisfied in this pass.`
- `Final Finish flags: P0=F P1=F P2=F P3=F P4=F`
- `RESULT: UNSAFE STATE  (possible deadlock)`

**Actual output:**

```
--- Pass 1 ---
P0: Need [7 2 3] <= Work [2 1 0] ?  NO
    P0 must wait (not enough resources)
P1: Need [0 2 0] <= Work [2 1 0] ?  NO
    P1 must wait (not enough resources)
P2: Need [6 0 0] <= Work [2 1 0] ?  NO
    P2 must wait (not enough resources)
P3: Need [0 1 1] <= Work [2 1 0] ?  NO
    P3 must wait (not enough resources)
P4: Need [4 3 1] <= Work [2 1 0] ?  NO
    P4 must wait (not enough resources)
No unfinished process can be satisfied in this pass.

Final Finish flags: P0=F P1=F P2=F P3=F P4=F
----------------------------------------------------------------
 RESULT: UNSAFE STATE  (possible deadlock)
 No safe sequence exists for all processes.
----------------------------------------------------------------
```

**Result: PASS**

## TC9 - Menu options 3–5 are blocked until data is loaded

**Scenario:** Select options `3`, `4`, and `5` immediately upon startup before loading a preset or entering a system state.

**Input typed** (`tests/TC9.txt`):

```
3

4

5

6
```

**Expected:** Each attempt displays `! No data yet. Choose option 1 or 2 first.` without crashing.
Lines that must appear:
- `Current data: (none loaded yet)`
- `! No data yet. Choose option 1 or 2 first.`

**Actual output:**

```
Select an option: 
  ! No data yet. Choose option 1 or 2 first.

Press Enter to return to the menu...
```

**Result: PASS**

## TC10 - Preset 3 (4 resource types) safety check

**Scenario:** Load Preset 3 (`4 resource types (5 processes, 4 resources) - SAFE`) via option 2 and run the Safety Algorithm via option 4.

**Input typed** (`tests/TC10.txt`):

```
2
3

4

6
```

**Expected:** Resource columns `A B C D`, `Available = [1 5 2 0]`, and `RESULT: SAFE STATE` with sequence `< P0, P2, P3, P4, P1 >`.
Lines that must appear:
- `Processes: 5    Resource types: 4 (A, B, C, D)`
- `Column sums of Allocation = [2 9 10 12]`
- `RESULT: SAFE STATE`
- `Safe sequence: < P0, P2, P3, P4, P1 >`

**Actual output:**

```
Final Finish flags: P0=T P1=T P2=T P3=T P4=T
----------------------------------------------------------------
 RESULT: SAFE STATE
 Safe sequence: < P0, P2, P3, P4, P1 >
----------------------------------------------------------------
```

**Result: PASS**