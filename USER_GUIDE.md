# User Guide

## 1. Requirements and Running

Python 3.6 or newer (uses only the Python standard library `sys`). From the folder holding `BANKERS_ALGO-GROUP-8.py`:

```
python BANKERS_ALGO-GROUP-8.py
```

*(On macOS or Linux, use `python3 BANKERS_ALGO-GROUP-8.py`.)*

In an IDE (VS Code, PyCharm, IDLE), open `BANKERS_ALGO-GROUP-8.py` and run it. Type your choices in the console and press **Enter** (including when prompted `Press Enter to return to the menu...`).

## 2. The Menu

```
 1. Enter new system state
 2. Load sample data set
 3. Show system state (Total, Allocation, Max, Need, Available)
 4. Run Safety Algorithm
 5. Resource Request (GRANT / WAIT)
 6. Exit
```

| Choice | What it does |
|---|---|
| 1 | Enter a custom system state (see Section 3). |
| 2 | Load one of the three built-in sample presets (see Section 4). |
| 3 | Display the current `Total`, `Available`, `Allocation`, `Max`, and `Need` tables. |
| 4 | Run the Safety Algorithm with a pass-by-pass trace. |
| 5 | Test whether a process's resource request should be granted or must wait. |
| 6 | Exit the simulator. |

Choices **3**, **4**, and **5** require a system state to be loaded first (choose **1** or **2**); otherwise the program prints `! No data yet. Choose option 1 or 2 first.`.

## 3. Entering a System State (Choice 1)

All numbers must be whole numbers (`0` or greater). Vectors can be separated by spaces or commas. The program asks, in order:

| Prompt | What to type | Example |
|---|---|---|
| `Number of processes (1-20):` | Whole number from `1` to `20` | `5` |
| `Number of resource types (1-10):` | Whole number from `1` to `10` | `3` |
| `Total vector (m values for A B ...):` | Total instances per resource type | `10 5 7` |
| `Allocation` matrix (`P0` to `Pn-1`) | Current resources held by each process | `0 1 0` |
| `Max` matrix (`P0` to `Pn-1`) | Maximum demand of each process | `7 5 3` |

*(The entire `Allocation` matrix is entered first, followed by the entire `Max` matrix.)*

**Input validation rules:**

- Letters, decimals, or negative numbers: `! Use whole numbers that are 0 or greater only.` (re-asks the prompt).
- Wrong number of values in a vector: `! Enter exactly M numbers (you entered K).` (re-asks the prompt).
- Sum of allocated resources exceeds `Total`: `! Column sums of Allocation [...] exceed Total [...]. Please re-enter the Allocation matrix.`
- A process's `Max` is smaller than its `Allocation`: `! Max must be >= Allocation [...] for Pi.` (re-asks that row).

## 4. Loading a Sample Data Set (Choice 2)

Instead of typing matrices manually, choose **2** to load one of three built-in presets:

| Preset | Description |
|---|---|
| 1 | **Textbook example (5 processes, 3 resources) - SAFE** (`Total = [10, 5, 7]`) |
| 2 | **Unsafe state (5 processes, 3 resources) - UNSAFE** (`Total = [10, 5, 7]`, `Available = [2, 1, 0]`) |
| 3 | **4 resource types (5 processes, 4 resources) - SAFE** (`Total = [3, 14, 12, 12]`) |

## 5. Reading the Output

**System State Tables (Choice 3)**

```
Total         A    B    C
             10    5    7

Process  | Allocation |    Max     |    Need   
         |   A   B   C |   A   B   C |   A   B   C
---------------------------------------------------
P1       |   2   0   0 |   3   2   2 |   1   2   2
...
Available     A    B    C
              3    3    2
```

- `Need = Max - Allocation` (remaining resources a process may still request).
- `Available = Total - column sums of Allocation` (free resources currently unallocated).
- Resource types are labeled `A, B, C, ...`.

**Safety Algorithm Trace (Choice 4)**

```
Step 1: Work = Available = [3 3 2]
        Finish = P0=F P1=F P2=F P3=F P4=F

--- Pass 1 ---
P0: Need [7 4 3] <= Work [3 3 2] ?  NO
    P0 must wait (not enough resources)
P1: Need [1 2 2] <= Work [3 3 2] ?  YES
    Work = [3 3 2] + Allocation [2 0 0] = [5 3 2]
    Finish[P1] = True  ->  P0=F P1=T P2=F P3=F P4=F
...
RESULT: SAFE STATE
Safe sequence: < P1, P3, P4, P0, P2 >
```

In each pass, the algorithm checks every unfinished process (`F`) to see if `Need <= Work`. When `YES`, the process finishes (`T`) and releases its `Allocation` back into `Work`. If all processes reach `T`, the system is **SAFE**; if an entire pass completes without any process finishing, the system is **UNSAFE** (deadlock is possible).

**Resource Request (Choice 5)**

Enter the requesting process index (`0` to `n - 1`, e.g., `1` for `P1`) and the request vector (e.g., `1 0 2`):

| Step | Check / Action | Outcome if Failed |
|---|---|---|
| Check 1 | `Request <= Need(Pi)` | **ERROR**: Process asked for more than its declared maximum claim. |
| Check 2 | `Request <= Available` | **WAIT**: Resources are not free right now. |
| Step 3 | Build tentative state (`Available -= Request`, `Allocation += Request`, `Need -= Request`) | — |
| Step 4 | Run Safety Algorithm on tentative state | **WAIT**: Tentative state is UNSAFE; request is rolled back. |
| Decision | Tentative state is SAFE | **GRANT**: Allocation is committed and system state updates. |

## 6. Quick Example Session

1. Start the program and enter `2`, then `1` to load **Preset 1 (Textbook example)**, then press **Enter**.
2. Enter `5` to test a resource request:

```
Requesting process number (0 to 4): 1
Request vector for P1 (3 values for A B C): 1 0 2
...
 DECISION: GRANT
 Tentative state is SAFE. Request is granted.
----------------------------------------------------------------
 The system state has been UPDATED with this allocation.
```

Full test cases and captured console traces are available in `TESTING.md`.