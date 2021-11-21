## Memory Management
Racket's a little strange, eh? Racket supports garbage collection _and_ explicit memory allocation. It's a little over my head, but there are a variety of `malloc` functions that allocate memory in ways that cause the garbage collector to treat it differently. I sincerely hope I never have to understand why they exist. 

[Source: Racket Docs](https://docs.racket-lang.org/inside/im_memoryalloc.html)

## Compiled

Racket is a compiled language, meaning the code is turned in to machine-readable bytecode in one fell swoop. Because a compiler sees all of the code at once it is able to make optimizations that an interpreter would not, and the fact that the code is already compiled means runtime is much speedier than an interpreter, as it has to convert to bytecode on the fly.

[Source for compiler pros/cons](https://www.guru99.com/difference-compiler-vs-interpreter.html)