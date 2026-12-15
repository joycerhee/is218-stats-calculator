# Learning log

## Part 1: Refactoring

- **Already knew:** In my OOP calculator, Add and Subtract were separate subclasses of an abstract Calculation, and each one had its own get_result(). History kept a private list and returned a copy.
- **Predicted:** I thought Calculation(1, 0, Operations.divide) might fail right away when I built it, since you can't divide by zero.
- **What happened:** It printed "built fine" first. The ZeroDivisionError only happened when I called get_result(). Building the object just stores the numbers and the function; the math runs later.
- **What changed:** Instead of one class per operation, there is now one Calculation that stores the function to use (like Operations.add) in self.operation. Operations.add without parentheses is the function itself; Operations.add(2, 3) actually runs it. History now saves (calculation, result) pairs so it can show the result later without redoing the math.
- **What my tests prove:** test_construction_does_not_call_math uses a spy function that records each call. The list is empty right after construction and has one call, (2.0, 3.0), after get_result(), so the math only runs when asked. It also shows the text "2" and "3" were converted to floats.