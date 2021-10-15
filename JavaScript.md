# Syntax and Semantics

One of the interesting points about the JavaScript syntax is that you do not declare types. There are only two types of values: fixed values, and variable values. Fixed values are things like strings and numbers, and variable values are, well, variables. The typing in JavaScript still exists, it just allows you to change types without explicitly telling it you are. It assumes you know what you are doing, which can be a good or a bad thing. To declare a variable, you can either call var, or let (and also const). Var is usable anywhere in the function and let is block scoped. 
```JavaScript
var x = 5;
var y;
let z = x
x = "sdsfsd"
```
The objects in JavaScript are collections of properties. They are a mapping of keys and values. Keys are strings (or symbols), values can be anything. +, -, *, /, ++, and -- all work like you expect them too. + can also concatenate strings.
```JavaScript
var x = {firstName:"Braeden", lastName:"Ruff"}; 
x.firstName = "Joe"
var y = x.lastName;

//this is how you make a comment in JavaScript
//interesting property of JavaScript is it works left to right
let x = 5 + 5 + "Cat"
//x = "10Cat"
let y = "Cat" + 5 + 5
//y = "Cat55"
/*
!!!!!!!!!!!!!!!!!!!!!!!!!!!
!!!!multi-block comment!!!!
!!!!!!!!!!!!!!!!!!!!!!!!!!!
*/
```

If you want to display something, you can do console.log("Hello World"). JavaScript is case sensitive and variable names can't start with a number. It's terminated with semi-colons again. JavaScript is used in-between the <script></script> tags in web browser. 

To declare a function don't need typing for parameters or a return type
```JavaScript
func_name(parameter, parameter){
   let do_stuff;
}
```

If statements are the same as java, including conditionals. For loops and while loops are the same as java. Arrays you don't need to say the type or size, JavaScript automatically creates the elements and appends. Indexing remains the same

# Data Structures and Libraries

To create a class in JavaScript you use the word class then you specify the constructor inside. You can also specify methods inside classes
```JavaScript
class Car {
   constructor(model, year) {
      this.model = model;
      this.year = year;
   }
   modelYear: function() {
      return this.model + " " + this.year;
   }
}

let myCar1 = new Car("Ford", 2012);
console.log(myCar1.modelYear());
```
The constructor must have the exact name constructor(). It is also important to know that a JavaScript class is NOT an object, it's a template for an object. The primitive values are booleans, null, undefined, number, BigInt, strings, symbols, arrays, and the rest are objects.  

JavaScript is a widely supported language, with popular libraries + frameworks such as jQuery and React. 

# Supported Paradigms

JavaScript is a multi-paradigm programming language.

### Object-Oriented Programming

JavaScript supports creation of objects that contain data and can be manipulated with functions. JavaScript is special in that it has prototypal inheritance, meaning it can create objects without classes. Prototypal inheritance also differs in that the child's behavior just links up to the parent class's behavior. The objects are also not linked to each other, they are just copies of behavior.

### Functional Programming

This type of programming declares what is done but isn't specific about how to do it. Unlike Java, we don't need to declare functions in a class in 
a JavaScript file. Functional programming makes use of lambda expressions, which basically just shorten the length of functions
```JavaScript
function(x) { return x * x};
//same as this
x => x*x;
```

### Procedural

Procedural programming is basically translated to "write down your steps your program should execute in order". 

# References

https://www.w3schools.com/js/js_syntax.asp

https://www.geeksforgeeks.org/difference-between-var-and-let-in-javascript/

https://www.w3schools.com/js/js_datatypes.asp

https://slideplayer.com/slide/8257645/

https://www.w3schools.com/js/js_classes.asp

https://dev.to/alamin__yusuf/paradigms-in-javascript-1m31#:~:text=Javascript%20is%20a%20multi%2Dparadigm,%2C%20procedural%2C%20and%20prototypal%20programming.

https://codeburst.io/javascript-prototype-cb29d82b8809

https://javascript.plainenglish.io/what-are-javascript-programming-paradigms-3ef0f576dfdb

https://academind.com/tutorials/functional-vs-oop-vs-procedural