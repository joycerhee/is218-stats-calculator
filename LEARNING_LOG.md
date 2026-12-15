# Learning log

## Part 1: Refactoring

- **Already knew:** In my OOP calculator, Add and Subtract were separate subclasses of an abstract Calculation, and each one had its own get_result(). History kept a private list and returned a copy.
- **Predicted:** I thought Calculation(1, 0, Operations.divide) might fail right away when I built it, since you can't divide by zero.
- **What happened:** It printed "built fine" first. The ZeroDivisionError only happened when I called get_result(). Building the object just stores the numbers and the function; the math runs later.
- **What changed:** Instead of one class per operation, there is now one Calculation that stores the function to use (like Operations.add) in self.operation. Operations.add without parentheses is the function itself; Operations.add(2, 3) actually runs it. History now saves (calculation, result) pairs so it can show the result later without redoing the math.
- **What my tests prove:** test_construction_does_not_call_math uses a spy function that records each call. The list is empty right after construction and has one call, (2.0, 3.0), after get_result(), so the math only runs when asked. It also shows the text "2" and "3" were converted to floats.


## Part 2: Factory

- **Already knew:** My OOP calculator's CLI had a dictionary that mapped command names to the Add and Subtract classes.
- **Predicted:** CalculationFactory.create("divide", 1, 0) would not fail, because the factory only builds the calculation.
- **What happened:** It returned a Calculation object, not a number. The ZeroDivisionError only happened later when get_result() was called.
- **What changed:** Choosing the operation and building the Calculation now happen in one place, CalculationFactory.create(). The dictionary stores functions without parentheses, so nothing runs yet. Names are cleaned with strip() and lower(), so " ADD " works. Only the dictionary lookup is inside try, so an unknown name becomes "Unknown operation" and a real math error isn't mislabeled.
- **What my tests prove:** test_factory_never_executes shows creating divide by zero succeeds and only get_result() raises, so the factory never runs the math. test_factory_reports_unknown_name shows a bad name gives a clear ValueError.


## Part 3: Flexible inputs

- **Already knew:** Part 1's Calculation only took exactly two numbers (a and b).
- **Predicted:** Operations.power(3, 4) would fail because exponent has to be named.
- **What happened:** It raised TypeError: "takes 1 positional argument but 2 were given." power(3, exponent=4) returned 81.0, and power(3) used the default exponent of 2 and returned 9.0.
- **What changed:** Calculation now stores a values tuple instead of a and b, so it works for one value (square, sqrt, power), two (add), or many (sum). In a definition, *values gathers positional arguments into a tuple and **options gathers named settings into a dict. In a call, * and ** unpack them again, so get_result() calls operation(*self.values, **self.options). The factory checks operand counts and allowed options before building, and still never runs the math. The old a/b tests were replaced because the interface changed on purpose, but they still check the same things.
- **What my tests prove:** test_construction_defers_execution_and_snapshots_inputs clears the original list after building and still gets 5, so the calculation keeps its own copy. test_reject_invalid_argument_contract shows wrong counts and unsupported options like add with exponent are rejected.


## Part 4: Commands

- **Already knew:** My OOP calculator had an abstract Calculation that required get_result(), and its CLI did each action directly in the loop.
- **Predicted:** After divide 1 0 failed, history would only show the three successful requests.
- **What happened:** history showed add, power, and sum only. The failed divide printed "Error: float division by zero" and the calculator kept running.
- **What changed:** CalculatorSession now runs a calculation and only records it after get_result() succeeds, so an error skips the add() line. Each action (calculate, history, clear, help) is a Command with execute() that returns text; the abstract Command class forces every command to have execute(). The CLI prepares a command, calls execute(), and prints the text. The CLI is the invoker, the session is the receiver, and the factory still only builds calculations.
- **What my tests prove:** test_failure_is_not_recorded shows a divide-by-zero command raises and leaves history empty. test_recovers_after_invalid_input sends three bad inputs and then add 2 3 still prints Result: 5.0000. test_contract_is_abstract shows a command without execute() can't be created.


## Part 5: Statistics and CSV

- **Already knew:** sum already took any number of values with *values, and the factory already handled named options like exponent.
- **Predicted:** stddev 10 20 30 40 50 typed and csv stddev values.csv would give the same answer, because both go through the same factory and calculation.
- **What happened:** Both printed Result: 15.8114. stddev 2 4 6 gave 2.0 (sample, ddof=1) and 1.6330 with ddof=0 (population). A missing file printed an Error and the calculator kept going.
- **What changed:** statistics.py uses a pandas Series for mean and standard deviation. Values are validated with numeric_values first so missing values are rejected instead of silently skipped. Mean needs at least 1 value and stddev needs at least 2; these are the app's rules, not pandas'. inputs.py only reads the CSV's value column into a list; the CLI passes that list into the same factory as typed numbers, so CSV is an input source, not a different operation.
- **What my tests prove:** test_sources_share_calculation_policy shows CSV and typed numbers give the same mean and stddev. test_missing_observation_is_rejected shows an empty cell raises an error instead of being dropped. test_recovers_from_csv_failures shows three bad files each print Error and add 1 2 still works after.


## Part 6: Processing a sequence

- **Already knew:** session.calculate only records a calculation in history if get_result succeeds.
- **Predicted:** add 2 3, divide 1 0, square 3 would give results [5.0, 9.0], one error, and 2 history entries.
- **What happened:** It printed ([5.0, 9.0], ['float division by zero']) and history had 2 entries. square 3 still ran after the divide failed.
- **What changed:** sequence.py loops over prepared Calculation objects with a try/except around each item, not around the whole loop, so one failure doesn't stop later items. else only appends real results. It reuses session.calculate, so the success-only history rule stays in one place instead of being copied into each caller.
- **What my tests prove:** one test shows a later item still succeeds after an earlier failure, and only the 2 successes are in history. The other shows an empty list returns ([], []) and changes nothing.

## Independent adaptation: count command

- **Requirement:** add a count action that reports how many successful calculations are saved in this session.
- **Predicted:** after add 2 3 and divide 1 0, count would say 1, because failed calculations never enter history. After clear it would say 0.
- **What happened:** count printed Saved calculations: 1, then Saved calculations: 0 after clear. count 5 printed Error: count does not accept values.
- **Design decisions:** count is an application action, so it is a new Command (CountCommand), not an Operation or a factory entry. It reads len(session.get_history()) instead of keeping its own counter, so the successful-only rule stays in the session and clear resets the count automatically. Adding it to the CLI's actions dictionary reused the existing "does not accept values" check.
- **Components affected:** commands.py (CountCommand and the HELP text), cli.py (import and actions dictionary), test_commands.py, test_cli.py. Operations, Calculation, the factory, History, and the session did not change.
- **What my tests prove:** test_count_reports_only_saved_successes_and_resets_on_clear shows a failure is not counted and clear resets the count. The 'count 1' case in test_reject_invalid_syntax shows count rejects extra values.
- **Limitation:** the count only covers this session and doesn't track failures; it is not saved after exit.