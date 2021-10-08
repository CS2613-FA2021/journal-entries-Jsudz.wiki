# Syntax & Semantics

## Types & operators

Most of the types & operators are identical or very similar to Java, However one interesting difference is that JS has a *number* type which eliminates the need to pick between int and double for when dealing with everyday numbers. The number type is effectively the same as a Double in Java, so when programming in JS, numbers will usually always be floating point unless an integer is specifically needed. [1]

## Program Structure

Again, a lot of of this is very Java-like so there is no need to comment on certain aspects. However:
* Console.log() is the JS version of System.out.println()
* The prompt() function is an interesting function to have built in. Having a default dialog box to prompt for input seems like a useful feature for prototyping or other programs where quick development is more important than looks

### About Functions

* The number of ways to declare a function in JS is surprisingly high:

The standard way, which has to be declared above any code where it is called: 
```javascript
const doWork = function(input){
      //TODO: the work
      return theWork;
};
```

The shorter way, can be declared at any point (note the lack of semicolon after the final bracket):
```javascript
function doWork(input){
     //work
     return theWork;
}
```

Ultra-short way that works well for one-liners:
```javascript
const multiply = (x, y) => x * y;
```
parentheses can be dropped if there is 1 parameter, {}'s must be added if the code is more than 1 line

* Parameters can be optional in JS.  a method can check if a parameter has been provided with 'if (paramName === undefined)', and extra parameters given when calling a function are simply ignored.

* A variable declared as "var" will be always be in the scope of the entire function it's defined in. Using "let", however, restricts the scope to the block of code it is defined in. This can be a loop, if, etc.

Sources:

[1] [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)

Unless otherwise specified, all information about the language comes from https://eloquentjavascript.net/


