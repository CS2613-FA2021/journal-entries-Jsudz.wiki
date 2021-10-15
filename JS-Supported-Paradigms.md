# Typing

JS supports dynamic and fixed typing.

# Object-Oriented

JS supports OO programming in ways similar to Java, but it also has its own features that differentiate it.

## Prototypes

In JS objects have prototypes that work in similar ways to class inheritance, so if a property is not found in the object that is called, its prototype will be check for those properties, and then the prototype's prototype, and so on. Creating an object with a specific prototype can be done simply by calling `Object.create(prototypeName).

Much like super class' methods can be overridden in Java, objects in JS can override their prototypes' methods. 

This flexibility means that JS supports polymorphism.

Source: Eloquent Javascript

# Functional

JS has First Class functions, meaning functions can be treated like other data types: assigned to variables, passed and returned form functions, etc. This also means it supports higher-order functions (functions that take functions as parameters, and/or return functions) 

JS also has functions like map() and streams to support functions like concise filtering of lists (and other things that go beyond my introductory understanding of FP)

In short, JS fully supports functional programming.

Source: https://medium.com/javascript-scene/master-the-javascript-interview-what-is-functional-programming-7f218c68b3a0

# Imperative/Declarative

JS supports imperative progragrmming, i.e. the same type of programming that all UNB CS student learn to begin with. When programming imperatively, JS can look almost exactly like Java.

However, using functions like the map() function above, JS can also support declarative programming, i.e. a more abstracted way of programming that focuses on describing the results more than outlining the exact steps to get those results.

Source: https://medium.com/javascript-scene/master-the-javascript-interview-what-is-functional-programming-7f218c68b3a0