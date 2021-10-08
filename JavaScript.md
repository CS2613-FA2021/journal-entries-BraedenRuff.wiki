# Syntax and Semantics

One of the interesting points about the JavaScript syntax is that you do not declare types. There are only two types of values: fixed values, and variable values. Fixed values are things like strings and numbers, and variable values are, well, variables. The typing in JavaScript still exists, it just allows you to change types without explicitly telling it you are. It assumes you know what you are doing, which can be a good or a bad thing. To declare a variable, you can either call var, or let (and also const). Var is usable anywhere in the function and let is block scoped. 
```JavaScript
var x = 5;
var y;
let z = x
x = "sdsfsd"
```
The primitive values are booleans, null, undefined, number, BigInt, strings, and symbols, and the rest are objects. The objects in JavaScript are collections of properties. They are a mapping of keys and values. Keys are strings (or symbols), values can be anything. +, -, *, /, ++, and -- all work like you expect them too. + can also concatenate strings.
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

# References

https://www.w3schools.com/js/js_syntax.asp

https://www.geeksforgeeks.org/difference-between-var-and-let-in-javascript/

https://www.w3schools.com/js/js_datatypes.asp

https://slideplayer.com/slide/8257645/

