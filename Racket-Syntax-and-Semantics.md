### Basic Operations

All operations in racket are done through functions, which means things don't always appear in the order we would typically write them for example, instead of writing 3-2 to subtract 2 from 3, you call the "-" function, which looks like ```(- 2 3)```

### Printing
There are no print statements in Racket. Instead, a function or variable will automatically output its return value to the console. for example, the above example ```(- 2 3)``` on its own will print "1" to the console.

### Lambda
Lambda functions are very useful in many situations such as in map functions. Ex: to decrement every number in a list, do: ```(map (lambda (x) (- x 1)) listName)```

### Language selection
Use ```#lang``` to set which racket language to use. the "racket" lang gives the basic racket feature set, but different langs like slideshow can be used to draw shapes, and, as its name suggests, is actually intended to make slideshows.