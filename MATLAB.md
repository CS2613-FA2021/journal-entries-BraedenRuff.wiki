# Syntax and Semantics

MATLAB is specially built language that revolves around the manipulation of numbers. It is like a very complex calculator. Each statement is evaluated by line and output to the console unless suppressed using a semi-colon. It is possible to end a statement with a comma as well.

The default operations +, -, /, and * work as expected as well as ^, sin, cos, tan, pi. Additionally you can divide by left side \ or by right / (ex: 10\2 = 0.2 and 10/2 = 5). You can also have regularly spaced elements using colon (1:9 = 1 2 3 4 5 6 7 8 9 and 1:2:9 = 1 3 5 7 9). Parenthesis are used as normal in PEDMAS or to enclose function arguments or array indices. This is different from other languages that use square brackets to get indexes. Instead, square brackets are used to declare an array by enclosing elements inside them. Also, arrays start at index 1 instead of 0. Finally, all f these operators are able to be applied to an array by using a dot in front (.* .+ ./)

The % sign is used to signify the beginning of a comment and continues until the next line. %{ and %} are used to comment multiple lines.

Variables can be assigned using the equals symbol. x = 5 would return x = 5 and y = x + 3 would return y = 8. Variable names start with a letter and then can be any amount of letters, digits, or underscores and is case sensitive. However, it may not exceed the length determined by namelengthmax. You can check how many characters MATLAB will allow you to save using l = namelengthmax (mine is 63).

You can also save your current variables in a file using the save filename command. It will store them in a .mat extension that can be reloaded using load filename

You can adjust the output format by using format and then the way you want to format it. For example, if you want a currency format then format bank would be helpful, and if you want it in scientific notation but only the first few decimals then format short e is what you want. If you want a fraction then format rat.

Arrays can also be formatted by using space or commas to go advance the row, and semicolons to advance the column. For example [1 2 3; 4 5 6; 7 8 9] is formatted like this 
1 2 3
4 5 6
7 8 9 

A string can be declared using single quotes x = 'hello'

# Data Structures and Libraries

There are many default functions available in the standard library for MATLAB. There is the ability to remove variables from memory using the clear command and to check which variables are in memory using the who or whos command. Global can declare variables out of scope. 

The fscanf reads data from a file and the fprintf prints data to a file, just like in C. Another command is disp that displays the contents of an array or string, and input waits for user input after displaying the inputted prompt.

Vectors and arrays also have many methods such as length, max, min, sort, sum, and prod. There are also less obvious ones such as logspace which creates a logarithmically spaced vector. The dot product and cross product are supported as well. 

Lastly, the graphing function has many inbuilt commands. Axis can set the limits of the axis, and plot will generate the xy plot and print will print the graph. 

You may also use your own functions. This is a simple example of how to declare and use a function
```MATLAB
function ave = average(x)
    ave = sum(x(:))/numel(x); 
end
z = 1:99;
ave = average(z)
```

# Supported Paradigms

MATLAB is a multi-paradigm language, but it is optimized for imperative and procedural. It also is a functional programming language and object oriented.

Since it is object oriented, it is possible to declare classes and object. A simple example is put below:
```MATLAB
classdef Hello
    methods
        function greet(obj)
            disp('Hello!')
        end
    end
end
x = Hello();
x.greet()
```
MATLAB is primarily imperative meaning it focuses on how a program should operate rather than what it should do (ie declarative). This makes it relatively easy to read and learn, however it is more prone to errors when editing, it is hard to optimize, and it can become bigger and more confusing quicker than a declarative language. Therefore, MATLAB is best suited for small to moderate sized applications.

MATLAB is in general a pass-by-value language. This means that modifying a variable in a function will not affect the underlying object and vice versa. However, you may do this by passing a handle-object. By default, objects, ints, strings, and arrays/matrices are value-objects, but handle-objects can be used when desired. https://www.mathworks.com/matlabcentral/answers/152-can-matlab-pass-by-reference

MATLAB is a dynamically typed language. The benefits of this approach come in the ease of use and it is faster because of the fewer keystrokes, however you trade in some control which can make it harder to debug. However, this is not usually a problem with MATLAB because you are primarily only working with numbers. 

There is limited support for polymorphism in MATLAB. It allows inheriting from a parent class (for example classdef childClass < parentClass) it does not support overloading function with different number of arguments. It also only overrides the function in the parent class if they have the same name declaration

# Under the hood

# References

https://www.tutorialspoint.com/matlab/matlab_syntax.htm

https://www.tutorialspoint.com/matlab/matlab_variables.htm

https://www.tutorialspoint.com/matlab/matlab_commands.htm

https://www.mathworks.com/help/matlab/ref/function.html

https://www.mathworks.com/matlabcentral/answers/152-can-matlab-pass-by-reference

https://en.wikipedia.org/wiki/MATLAB
