## Functional Programming

Unlike Java or Python where functional programming is a option, Racket is purely functional. This means that rather than typing out instructions procedurally, even the simplest operations such as simple arithmetic are performed by calling functions. Generally, few variables are declared explicitly, and the output of one function is often fed directly into the next. Here are a couple of the main rules of functional programming:

### Immutability

variables declared in Racket are immutable, meaning they cannot be changed once they are assigned. this is to reduce the possibility of "side-effects" where a function modifies data outside of its scope. This also eliminates some typical procedural ways of performing  things like loops, since incrementing counters is no longer practical. Instead this encourages a different way of programming, like implementing recursive functions instead of typical loops.

### First-class Functions
In racket, functions can be passed around like any other variable. a function that takes a function that takes a variable as its parameter or returns a function is called a higher-order function.

[Source for Func. Prog. rules](https://www.infoworld.com/article/3613715/what-is-functional-programming-a-practical-guide.html)

## Declarative programming 

Because Racket is functional, it inherently leans towards being declarative, i.e. it allows coding by describing the intent of the code rather than explicity typing out each step. for example the task "check every element of a list against a predicate and return true only if each check returns true and false otherwise" would require several lines procedurally, but that exact functionality is accomplished with the `andmap` function
