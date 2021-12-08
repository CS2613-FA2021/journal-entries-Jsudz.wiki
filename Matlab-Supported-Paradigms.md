## Imperative

Matlab is primarily a procedural language, meaning it typically requires the programmer to lay out their intent step-by step, which is the "classic" way of programming in languages such as C.

## Functional

I wouldn't describe MATLAB as a functional language, but it does have the capability to do functional things. It does have first-class functions in the form of function handles, but it doesn't seem to be what MATLAB is really about. I personally didn't see much of a use for functional programming in the assignments, and I usually like to use a nice functional one-liner when I can.

Function handles source: https://www.mathworks.com/help/matlab/function-handles.html

## Declarative

Most online info seems to suggest Matlab is an imperative language, but i found that it can be quite declarative especially when working on arrays which is one of MATLAB's key focuses. For example, vectorized operations seem to me like a very declarative thing, as it condenses things like "I would like a matrix of booleans corresponding to which strings in a given matrix match a given string" to `strcmp(matrix, string)`, for example. Programming imperatively is certainly an option in Matlab, and it's sometimes necessary to work that way, but it is also declarative in the right context.

## Object-oriented

Matlab supports OOP. I don't think many people use it that way, though.