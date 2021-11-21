### Pairs
Pairs are a key data structure in Racket that are used in many places. typically they are create by calling `(cons firstItem secondItem)`. The first item can be retrieved by calling `(car pairName)` and the second can be retrieved with `(cdr pairName)`.

### Lists
Lists in Racket are linked lists of pairs where the first element is a value, and the second item is either the continuation of the list or null. lists can be operated on with a number of functions, such as `for-each` which simply calls a function on each element of a list, ignoring the return value, `map` which sets returns a list with the return of each function call, or foldl which allows the user to define how the results of each call are accumulated as a functional language there are many, many other functions for operating on lists, but those are some prominent ones.

Source: [Racket Docs](https://docs.racket-lang.org/reference/pairs.html)