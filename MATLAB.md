# Syntax and Semantics

MATLAB is specially built language that revolves around the manipulation of numbers. It is like a very complex calculator. Each statement is evaluated by line and output to the console unless suppressed using a semi-colon. It is possible to end a statement with a comma as well.

### Basic Syntax

The default operations +, -, /, and * work as expected as well as ^, sin, cos, tan, pi, sqrt, among other functions. Additionally you can divide by left side \ or by right / (ex: 10\2 = 0.2 and 10/2 = 5). You can also have regularly spaced elements using colon (1:9 = 1 2 3 4 5 6 7 8 9 and 1:2:9 = 1 3 5 7 9). Parenthesis are used as normal in PEDMAS or to enclose function arguments or array indices. This is different from other languages that use square brackets to get indexes. Instead, square brackets are used to declare an array by enclosing elements inside them. Arrays start at index 1 instead of 0, again, unlike other languages. Finally, all of these operators are able to be applied to an array by using a dot in front (.* .+ ./)

The % sign is used to signify the beginning of a comment and continues until the next line. %{ and %} are used to comment multiple lines. https://www.tutorialspoint.com/matlab/matlab_syntax.htm

### Variables

Variables can be assigned using the equals symbol. x = 5 would return x = 5 and y = x + 3 would return y = 8. Variable names start with a letter and then can be any amount of letters, digits, or underscores and is case sensitive. However, it may not exceed the length determined by namelengthmax. You can check how many characters MATLAB will allow you to save using l = namelengthmax (mine is 63).

You can also save your current variables in a file using the save filename command. It will store them in a .mat extension that can be reloaded using load filename. https://www.tutorialspoint.com/matlab/matlab_variables.htm

### Formatting

You can adjust the output format by using format and then the way you want to format it. For example, if you want a currency format then format bank would be helpful, and if you want it in scientific notation but only the first few decimals then format short e is what you want. If you want a fraction then format rat.

Arrays can also be formatted by using space or commas to go advance the row, and semicolons to advance the column. For example [1 2 3; 4 5 6; 7 8 9] is formatted like this <br/>
1 2 3<br/>
4 5 6<br/>
7 8 9<br/>

A string can be declared using single quotes x = 'hello'

### Thoughts

The syntax of MATLAB is very simple and self-explanatory. It is clearly optimized for numerical manipulation and simplified itself for that purpose. However, it would be hard to do more complex things as MATLAB is very limited.

# Data Structures and Libraries

### Standard Library

There are many default functions available in the standard library for MATLAB. There is the ability to remove variables from memory using the clear command and to check which variables are in memory using the who or whos command. Global can declare variables out of scope. 

There are many ways to read data from a file. readtable puts a comma separated list into a table, fscanf reads a file using a scanner, and the fprintf prints data to a file, just like in C. Another command is disp that displays things to the console, including the contents of an array. input("prompt") waits for user input after displaying the inputted prompt.

Vectors and arrays also have many methods such as length, max, min, sort, sum, and prod. There are also less obvious ones such as logspace which creates a logarithmically spaced vector. The dot product and cross product are supported as well. Matrices are arrays in 2 directions, and cells are containers that allow the storage of any data.

Lastly, the graphing function has many inbuilt commands. Axis can set the limits of the axis, and plot will plot many things onto a graph like an xy point, a fit line. hold on is a command that allows you to overlay many graphs on top of each other https://www.tutorialspoint.com/matlab/matlab_commands.htm

### Functions

You may also use your own functions. This is a simple example of how to declare and use a function
```MATLAB
function ave = average(x)
    ave = sum(x(:))/numel(x); 
end
z = 1:99;
ave = average(z)
```
https://www.mathworks.com/help/matlab/ref/function.html

### Custom Libraries

Few custom libraries are available on MATLAB compared to other programming languages, but it does have a pretty good standard library and also provides a way to interface with others using Simulink. One we used in the assignment was curve fitting toolbox.

### Pros and cons

I myself am not used to the array declarations or methods to manipulate the data, but I can see that these would be handy and fast to use once mastered. I also do not fully understand cells

# Supported Paradigms

MATLAB is a multi-paradigm language, but it is optimized for imperative and procedural. It also is a functional programming language and object oriented. https://en.wikipedia.org/wiki/MATLAB

### Object Oriented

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
https://www.geeksforgeeks.org/object-oriented-programming-oops-in-matlab/

### Imperative 

MATLAB is primarily imperative meaning it focuses on how a program should operate rather than what it should do (ie declarative). This makes it relatively easy to read and learn, however it is more prone to errors when editing, it is hard to optimize, and it can become bigger and more confusing quicker than a declarative language. Therefore, MATLAB is best suited for small to moderate sized applications.

### Pass-by-value

MATLAB is in general a pass-by-value language. This means that modifying a variable in a function will not affect the underlying object and vice versa. However, you may do this by passing a handle-object. By default, objects, ints, strings, and arrays/matrices are value-objects, but handle-objects can be used when desired. https://www.mathworks.com/matlabcentral/answers/152-can-matlab-pass-by-reference

### Typing

MATLAB is a dynamically typed language. The benefits of this approach come in the ease of use and it is faster because of the fewer keystrokes, however you trade in some control which can make it harder to debug. However, this is not usually a problem with MATLAB because you are primarily only working with numbers. 

### Polymorphism

There is limited support for polymorphism in MATLAB. It allows inheriting from a parent class (for example classdef childClass < parentClass) it does not support overloading function with different number of arguments. It also only overrides the function in the parent class if they have the same name declaration. https://www.geeksforgeeks.org/object-oriented-programming-oops-in-matlab/

### Thoughts

Again I am left with the feeling that MATLAB is limited. It isn't necessarily a bad thing, though, as since it doesn't have to generalize, it can do the thing it is good at better. It would be nice to have more options though.

# Under the hood

### Scripting vs Compiled

MATLAB has some pre-compiled functions at its core, but is otherwise a scripting language. It doesn't need an explicit compilation step. In MATLAB the human readable code remains the base and the JIT accelerator reorders/removes redundant code, and optimizes the commands.

### Memory management

To store arrays, MATLAB allocates a block of memory and stores the memory in that block one after the other. It also stores information on what is stored in the block, and how much in a smaller memory block called the header. In most cases the header memory is insignificant, however there may be use to storing one big array rather than several small ones. If you add elements to the array, MATLAB will find a new code block that can contiguously store the array. Then it will copy it's original contents to the new block in memory and free up the old block. If you remove elements it just shrinks the block it's already in. 

If you have array A = [0,1,2] and you make B = A, at first MATLAB doesn't assign a new block, it just points to the same location in memory as A. However, if you modify the contents of A or B, then it will create a separate array for B first, and then perform the function. This method of memory allocation also applies to arguments, in that they point to the reference unless modified.

Although arrays must be in a contiguous block, cells can be in many different blocks. That's because the header also contains the details of it's construction.

Because MATLAB has so many different memory types for numbers, it is more effectively able to allocate data than other programming languages. https://www.mathworks.com/help/matlab/matlab_prog/memory-allocation.html

### Direct memory access

MATLAB is a high level language, and it doesn't allow direct access to memory. 

### Interoperability

The interoperability of MATLAB is actually pretty good. It allows C/C++, Fortran, Java, and Python to use the MATLAB engine within their own programming environment. https://www.mathworks.com/products/matlab/matlab-and-other-programming-languages.html

### Thoughts

The memory management for MATLAB is pretty standard. Although it uses a header unlike some languages, and the way it only allocates memory in functions if the value changes is a good optimization. I was also surprised that it was interoperable with so many well known languages. 

# References

https://www.tutorialspoint.com/matlab/matlab_syntax.htm

https://www.tutorialspoint.com/matlab/matlab_variables.htm

https://www.tutorialspoint.com/matlab/matlab_commands.htm

https://www.mathworks.com/help/matlab/ref/function.html

https://www.mathworks.com/matlabcentral/answers/152-can-matlab-pass-by-reference

https://en.wikipedia.org/wiki/MATLAB

https://www.geeksforgeeks.org/object-oriented-programming-oops-in-matlab/

https://www.mathworks.com/products/matlab/matlab-and-other-programming-languages.html

https://www.mathworks.com/help/matlab/matlab_prog/memory-allocation.html