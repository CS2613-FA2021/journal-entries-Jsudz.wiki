# Memory Management

Javascript's memory is managed via Garbage collection [1], meaning the programmer is not in direct control of memory, and does not have to deal with allocating or deallocating. It also means that, unlike C, the programmer cannot access or perform arithmetic on memory pointers. While this limits some lower-level functionality, for most applications GC is simpler to program for, and not allowing the program access to memory ensures better security.

# Interpreter
There are many different JavaScript engines, all of which perform the same function of interpreting JS code line by line and turning it into machine-readable instructions. These different engines allow JS code to be run on many different types of browsers, and other applications. The various engines also mean that Javascript will run on any OS with the proper engine. [2]

# Integrating Other Languages
After some research, there seems to be various ways to run other languages within JS, some of which involve additional libraries to interface wth languages like c++. JS is also able to run programs from other languages as child processes [3]. Overall, it seems like running code from other languages is very possible, but may require some addons depending on the language.


Sources:

[1] : https://developer.mozilla.org/en-US/docs/Web/JavaScript/Memory_Management

[2] : https://web.archive.org/web/20181208123231/http://developer.telerik.com/featured/a-guide-to-javascript-engines-for-idiots/

[3] : https://dev.to/gloriousloaf/running-other-languages-with-node-and-javascript-4n7b