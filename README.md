# Design Patterns Stats Calculator

IS 218 worked example: my OOP calculator extended over six parts with static operations, callable composition, a Simple Factory, Commands, pandas statistics, a CSV input source, sequence processing, and one independent adaptation (`count`).

Prerequisite: my completed OOP calculator is at https://github.com/joycerhee/is218-calculator-patterns. Part 1 here refactors that design (operation subclasses → static operations stored as callables in one Calculation class).

## Setup

Requires Python 3.11+ (developed on 3.13).

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

## Run

```bash
python -m calculator
```

Example session:

```
> add 2 3
Result: 5.0000
> power 3 exponent=4
Result: 81.0000
> stddev 10 20 30 40 50
Result: 15.8114
> csv stddev values.csv
Result: 15.8114
> divide 1 0
Error: float division by zero
> count
Saved calculations: 4
> history
> clear
> exit
Goodbye!
```

Commands: `add/subtract/multiply/divide A B`, `square/sqrt VALUE`, `power VALUE exponent=N`, `sum/mean/stddev VALUES` (`stddev ddof=0` for population), `csv mean/stddev PATH`, `history`, `count`, `clear`, `help`, `exit`.

## Test

```bash
python -m pytest -q
```

76 tests pass. GitHub Actions runs the same suite on Python 3.11–3.14 for every push. The 2 warnings come from numpy during the overflow tests on purpose; the app turns that overflow into an error.

## Design explanations

### Subclasses → callable composition, and why inheritance stays for commands
My earlier calculator had a Calculation subclass per operation (e.g. an Add class). Now there is one `Calculation` class that **stores a callable** (like `Operations.add`) and calls it in `get_result()`. Adding an operation means adding one static method and one registry entry instead of a new class. Inheritance is still useful for **commands**: `Command` is an abstract base class with `execute() -> str`, so every action must follow the same contract and the CLI can run any of them the same way.

### Static vs instance methods
`Operations` methods are `@staticmethod` because they only use their arguments and need no object state. `CalculatorSession.calculate`, `History.add`, and `Command.execute` are instance methods because they use state stored on the object (the session's history, the command's session).

### Callable vs call
`Operations.add` (no parentheses) is the callable: the function itself, stored for later. `Operations.add(2, 3)` is a call: it runs now and returns 5. The factory stores the callable; only `get_result()` calls it.

### Operands vs named settings; collection vs unpacking
Operands are the positional values (`3` in `power 3`). Named settings are options like `exponent=4` or `ddof=0`. In `create(name, *values, **options)`, `*` and `**` **collect** extra arguments into a tuple and a dict. In `self.operation(*self.values, **self.options)`, the same symbols **unpack** them back into separate arguments.

### Factory construction vs command execution
The **factory** chooses and builds a `Calculation` without running it. A **command** is an application action that actually does something when `execute()` is called.

**Successful trace, `power 3 exponent=4`:** the CLI splits the text into name `power`, values `["3"]`, options `{"exponent": "4"}`. `CalculationFactory.create` looks up `Operations.power`, checks that 1 value is allowed and that `exponent` is an allowed option, converts it to a float, and returns a `Calculation`. Nothing has been computed yet. The CLI wraps it in a `CalculateCommand`, and `execute()` calls `session.calculate`, which runs `get_result()` (81.0) and **then** records `(calculation, 81.0)` in history. It prints `Result: 81.0000`.

**Failed trace, `divide 1 0`:** the factory builds the Calculation successfully, because 2 numeric values are valid. During `execute()`, `get_result()` raises `ZeroDivisionError`. Because the session calculates before recording, `history.add` is never reached, so nothing is saved. The CLI catches the error, prints `Error: float division by zero`, and asks for the next request.

### History ownership and the shallow copy
`History` keeps a private `_entries` list, and only its own methods change it. Commands go through the session instead of editing the list. `get_history()` returns a **shallow copy**, so clearing or appending to the returned list can't change the real history (tested). The limit: it's shallow, so the Calculation objects inside are the same objects, not copies.

### Saved results are not recalculated
History stores the result next to the calculation, and `history` prints that saved result. It doesn't call `get_result()` again, so displaying history never repeats work or produces a different answer.

### EAFP and LBYL decisions
- **EAFP** (try first, handle the error): the factory's registry lookup catches `KeyError` → `Unknown operation`. `float()` conversion catches bad text → `Values must be numeric.` Divide lets Python raise `ZeroDivisionError` instead of pre-checking.
- **LBYL** (check first): operand counts, allowed option names, duplicate options, `ddof` must be 0 or 1, and minimum observations (mean ≥ 1, stddev ≥ 2). These are this app's rules, so I check them before running.

### Sample vs population standard deviation
Default is **sample** (`ddof=1`), dividing by n−1. `ddof=0` gives **population**, dividing by n. For `2 4 6`: sample = 2.0000, population = 1.6330. Both require at least 2 values.

### CSV as another input source
`read_csv_values` only reads the `value` column into a list. The CLI passes that list into the same factory as typed numbers, so `csv stddev values.csv` and `stddev 10 20 30 40 50` give the same 15.8114 under the same rules. Missing cells are rejected rather than silently skipped.

### Processing a sequence (Part 6)
`execute_sequence(session, calculations)` puts the try/except around **each** item, so one failure doesn't stop later items. It reuses `session.calculate`, so only successes enter history. `add 2 3, divide 1 0, square 3` → results `[5.0, 9.0]`, one error, two history entries.

## Independent adaptation: `count`

**Requirement:** report how many successful calculations are saved in this session.

**Design:** `count` is an application action, so it's a new `CountCommand`, not an Operation or factory entry. It returns `len(session.get_history())`