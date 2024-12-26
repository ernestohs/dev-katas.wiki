The '''Fibonacci sequence''' is a sequence F<sub>n</sub> of natural numbers defined recursively:

F<sub>0</sub> = 0

F<sub>1</sub> = 1

F<sub>n</sub> = F<sub>n-1</sub> + F<sub>n-2</sub>, if n>1

==Assignation==

Write a class for Fibonacci numbers, this should include a method that will get the Nth number of the sequence. 

Solutions can be iterative or recursive (though recursive solutions are generally considered too slow and are mostly used as an exercise in recursion).

The sequence is sometimes extended into negative numbers by using a straightforward inverse of the positive definition:

F<sub>n</sub> = F<sub>n+2</sub> - F<sub>n+1</sub>, if n<0

Support for negative n in the solution is optional.