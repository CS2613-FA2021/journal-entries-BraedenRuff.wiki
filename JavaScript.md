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

If statements are the same as java, including conditionals, there is the added functionality of checking types as well as equality with an additional = sign (ex: == vs ===), the three equals signs means it will check types. For loops and while loops are the same as java. Arrays you don't need to say the type or size, JavaScript automatically creates the elements and appends. Indexing remains the same. 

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
The constructor must have the exact name constructor(). It is also important to know that a JavaScript class is NOT an object, it's a template for an object. The primitive values are booleans, null, undefined, number, BigInt, strings, symbols, and the rest are objects. Arrays and dictionaries are a type of object. Arrays and dictionaries are classified as objects.

JavaScript is a widely supported language, with popular libraries such as jQuery, React, angular, Bootstrap, and Node JS. 

I used node JS, and it uses the ES6, which is basically a large update to JavaScript. One things it changed was how you import files. To accomplish this, do const FileStuff = require('myFile'); and in the file exporting at the bottom you can do module.exports for classes or just exports.functionName for functions.

There is also not a great way to restrict functions and properties from outside the object. Encapsulation is a bit more difficult on JavaScript I found.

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

Procedural programming is basically translated to "write down your steps your program should execute in order". Like Python, there is no need for a main method. 

### Misc

JavaScript allows for both imperative and declarative styles, however, it's more common to use imperative style. In JavaScript all functions always pass-by-value. This means JavaScript copies the values of the arguments inside the function, so changing them inside the function won't affect them outside the function. However, objects are unique. Internally, objects names are variables that reference the actual object, so it is possible to change objects even in other functions. It will not work if you reassign the object though, because it will change it's pointer, you can only adjust individual attributes.
```JavaScript
function square(x) {
    x = x * x;
    return x;
}
var y = 10;
console.log(y); // 10 -- no change
function turnOn(machine) {
    machine = {
        isOn: true
    };
}
function turnOn2(machine) {
   machine.isOn = true;
}

var computer = {
    isOn: false
};

turnOn(computer);

console.log(computer.isOn); // false;

turnOn2(computer);
console.log(computer.isOn); // true;
```

One of JavaScripts most signature features is it's a very dynamically typed language. However, it can be converted into static typing using TypeScript if you prefer. Polymorphism is easily implemented into JavaScript using the extends keyword, just like Java. As I discussed above, JavaScript uses prototypal polymorphism. This basically means each object holds a link to another object called prototype. That prototype object has its own prototype and so on until the base object which has null as its prototype.

If you want to access a property it'll check the base object, then it'll check the next and so on until it finds the property or it reaches the end of the prototype chain. A simple look at what is happening is shown below

```JavaScript
let Car = function() {
   this.brand = "Toyota";
   this.year = 2010;
}
let a = new Car();
a.prototype.numWheels = 4;
a.prototype.mileage = 25000;
//there are 4 links in the chain:
//{brand: "Toyota", year:2010}---->{numWheels: 4, mileage: 25000}---->Object.prototype---->null
```

# Under the Hood

### Scripting 

As the name implies, JavaScript is a scripting language, meaning it isn't compiled it is interpreted. This has benefits and drawbacks. For example, scripting languages are done in a runtime environment so they are platform independent. It allows dynamic typing. Typically, they are faster to debug as there is not the additional time required to recompile your program, and have a smaller program size. Because it is interpreted, it allows JavaScript to be dynamically typed and offer other flexible features.

The down side is mainly the speed. Scripting language have a much worse performance when compared to compiled languages. This is because the process of translating the code takes time, and is particularly noticeable in larger projects. Scripting languages are most suited for small projects or being the glue that holds together other programs.

### How JavaScript interprets

JavaScript goes through 3 steps before it can be run on the JS virtual Machine. First, it tokenizes your code. Such as splitting up var age = 7; to var, age, =, 7, and ;. Then it parses the tokens and turns them into a tree of nested elements that is understood by the Abstract Syntax Tree. Then, the byte-code is generated, ran on the JS Virtual Machine, and then optimized by the JIT compiler.

### Memory Management

![Picture of memory life cycle](https://felixgerschau.com/static/87cb911a5bdda814cdc38a1679e327e5/5a190/memory-life-cycle.png)

Memory management in JavaScript works much the same way Java does. The stack stores primitive data structures and references, and the heap stores the objects that are referenced on the stack and functions.

The stack's memory is handled by the pushing and popping of stack frames, whereas the heap has memory assigned to it on the creation of data, and is removed when it is no longer has an existing reference on the stack. The stack has fixed amounts of memory that will be allocated at compile time, and the heap will allocate memory as needed at runtime.

The garbage collector is not perfect, as there is no algorithm that is able to tell with 100% accuracy if data is needed or not anymore, but it makes a good approximation using the mark and sweep algorithm, which marks if the reference to the heap memory are reachable from the root object, and if they aren't it marks them and gets rid of them afterwards. All modern browsers use this method. As a result, JavaScript uses more memory than it actually needs. Also, the garbage collector is ran periodically but we don't know exactly when to run it so it consumes some amount of computation power, though it is largely unnoticeable. The developer also has to be careful with memory leaks.

JavaScript users don't have direct access to the memory, so if that is required you are better off choosing a lower level language. 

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

https://www.javascripttutorial.net/javascript-pass-by-value/

https://www.freecodecamp.org/news/compiled-versus-interpreted-languages/

https://blog.greenroots.info/javascript-interpreted-or-compiled-the-debate-is-over

https://felixgerschau.com/javascript-memory-management/