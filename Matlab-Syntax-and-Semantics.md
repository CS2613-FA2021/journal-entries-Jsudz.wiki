## Basic Arithmetic

Matlab's standard arithmetic operators are relatively standard (+,-,*,/,etc.) with the slightly notable inclusion of exponents with "^", which is somewhat unique compared to other languages, where a function usually has to be called for exponents. However, more unique is Matlab's vector and matrix arithmetic. Most functions and operators that would be expected to take single numbers can take vectors and matrices, for example `c=a+b` could be two vectors being added together element-wise (i.e. c(1) =a (1) + b(1), c(2) = a(2) + b(2), etc.). Not only do these make operations on vectors a lot cleaner, Mathworks documentation says that it is faster to use these operations than typical loops.

sources on Vector/matrix math: 
https://www.mathworks.com/help/matlab/matlab_prog/vectorization.html
https://www.mathworks.com/help/stateflow/ug/operations-for-vectors-and-matrices.html

## Arrays

Arrays of numbers can be created concisely with the following notation: `1:10`, which in this case creates an array with the numbers from 1 to 10. alternatively, `1:0.1:10` creates an array with all values between 1 and 10 in increments of 0.1 (i.e. [1, 1.1, 1.2,...9.8, 9.9, 10]). There are many ways to initialize vectors and matrices using functions such as `linspace` which populates a matrix or variable with random values in a given range.

## Loops

Loops in Matlab are interesting. a simple for loop that prints 1 through 10 looks like this:
```
for i = 1:10
   disp(i)
end 
```
Since `1:10` is just notation for an array containing all values from 1 to 10, any array can be substituted in its spot and the for loop will iterate over its values, like a "for each" loop in languages such as Java or Python.
