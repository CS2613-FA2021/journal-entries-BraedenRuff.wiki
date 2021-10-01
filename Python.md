# Syntax
The syntax of Python is one of it's selling points because it forces the coder to have good indentation. Instead of semi-colons, Python uses a new line and proper tabs to differentiate between separate lines of code. I personally enjoy this feature, though I often have to delete semi-colons and braces out of habit. Python would be easy to learn for this reason, and it is easy to write as well. 

Python also doesn't specify data types. A pro to this design decision is that it takes less keystrokes to code, but it can be confusing what you're working with and you can overwrite a variable with a wrong datatype easier. In general, dynamic typing (like what Python does) is also slower than static typing (like what Java does). Python is known as a slow language and the dynamic typing is part of the reason. It is also hard on memory so for applications that are memory intensive it is not recommended to use Python.

For loops are also much different in Python. The default 'for loop' in Python is like the 'foreach loop' in Java, and accesses the members of the array. 
You also use colons in 'for loops' and conditional statements in Python instead of braces like other languages. Also, if you want the logical and/or you type out the words 'and' or 'or' instead of && or ||

Arrays do not exist in Python! Instead Python uses lists that aren't typed or have a maximum size. While this makes it easier for the programmer, it also makes it less efficient.

### Example Code
```Python
list = []
a = 32
b = 83
c = a + b
list.append(a)
list.append(b)
list.append(c)
for i in list:
    print i
```
```Java
int[] array = new int[3];
int a = 32;
int b = 83;
int c = a + b;
array[0] = a;
array[1] = b;
array[2] = c;
for (int i = 0; i < list.length; i++) {
    System.out.println(i);
}
```
# Data Structures and Libraries
Other than arrays not existing, there are some notable differences between Python and Java or C. The constructor for classes in Python is __init__(). Also, for most methods, you'll need to reference the object itself. It seems all the attributes of the object are available regardless of scope as long as you have a reference to the object. This implies the classes contain the information for the methods instead of the objects themselves. 

There is also a difference between class variables and instance variables
```Python
class BigDog(Dog):
    a = 5
    def __init__(self, name, weight, numDays, age):
        super().__init__(name, weight, numDays)
        self.age = age
```
In this example, a is a class variable and age is an instance variable. If you changed a using BigDog.a = 6, it would affect all objects that belong to this class, whereas if you instantiated a BigDog object Spot, and then changed Spot.a = 6, it would only change Spot's a variable. If you changed age it would only affect the instance of the object you are calling the method on.

While I haven't had the need to access any specialized libraries yet, I've heard that the Python libraries are very good, particularly for AI stuff. The default libraries I've used, and print() is much less time consuming than System.out.println().

# Supported Paradigms

Python supports three types of paradigms 
* Object oriented programming paradigms
* Procedure Oriented programming paradigms
* Functional programming paradigms

Object oriented programming means instances of a class can contain data and methods. It also helps with encapsulation and reusability via polymorphism. However, it is slow when compared to other paradigms and sometimes are not suitable. With Python specifically, attributes are always public. Numbers are objects as well, as opposed to being structures in Java.

In Python, classes have an extra parameter in their methods called self, that references the current instance of the class. The constructor for a class in Python is __init__(). 

Unlike in Java, there is no main method. The file itself is the starting point, and it executes line by line starting from the top to the bottom. Instead of forcing you to use classes, blocks of code are grouped together by function. This is called procedural programming. 

Lastly, Python supports functional programming. Basically, this means you do not change the state of the program. It's like a black box, given the same input, you will get the same output. The data is also immutable, and can be done without following a particular order while executing. Also, it . Recursion is used to loop in functional programming.

Python is usually coded imperatively, however it can be declarative if necessary. 

An interesting thing about Python is it is a pass-by-object-reference language. It is not a pass-by-value language, which means if you change a variable in a method you don't change the original object. Nor is it a pass-by-reference language, where the two variables are identical. It is a pass-by-object-reference language, which means the two variables both contain pointers to the object in memory, but manipulation with the variable, such as reassigning to a different point in memory, will not affect the original variable. Other than niche cases, it's basically a pass-by-reference language though.

Python is dynamically typed language. This means you don't have to assign the type before declaring a variable. However, it does have types. You can see what datatype you are using via the type(object) method

# Under the Hood

Scripting languages are languages that don't require compilation and are instead directly interpreted. Since Python can do both, it is both a scripting and programming language. When Python does compile, it doesn't go into machine language, it is changed into bytecode that will then be read by a virtual machine. However, it also doesn't invoke a compiler, it is implicit when you run a .py file.

Memory management is done by the Python Memory Manager. Everything in Python is an object, and when not needed anymore the PMM will reclaim it. There is a private heap that contains the objects and data structures used in your Python code, and the raw memory allocator communicates with your operating system to ensure you have space on your private heap. Python then groups chunks of memory of the same size together. If the object is destroyed it fills the space with a new object the same size. The stack contains the methods and variables. The stack works the same as in C.

Python is a high-level language, so generally you don't need to have direct access to memory unless you're interfacing with C applications. Python is pretty good at interfacing with other languages and has an extensive library collection. However, Python is very sluggish. It is around 40 times slower than the equivalent C or C++ program. The AI modules in Python are mostly written in C/C++ for this reason.


# References
https://www.geeksforgeeks.org/constructors-in-python/

https://www.programiz.com/python-programming/methods/built-in/round

https://www.w3schools.com/python/python_casting.asp

https://www.csee.umbc.edu/courses/331/fall10/notes/python/python3.ppt.pdf

https://www.w3schools.com/python/python_user_input.asp

https://www.w3schools.com/python/python_lists.asp

https://www.w3schools.com/python/python_lists_add.asp

https://www.w3schools.com/python/python_lists_remove.asp

https://www.w3schools.com/python/python_for_loops.asp

https://appdividend.com/2019/08/16/null-object-in-python-example-python-null-value-tutorial/

https://realpython.com/python-super/

https://www.reddit.com/r/learnpython/comments/6shpn9/what_are_the_disadvantages_of_not_declaring/

https://rushter.com/blog/python-class-internals/

https://www.geeksforgeeks.org/programming-paradigms-in-python/

https://www.geeksforgeeks.org/python-oops-concepts/

https://www.geeksforgeeks.org/functional-programming-in-python/

https://stackabuse.com/functional-programming-in-python/

https://thepythonguru.com/is-python-a-programming-language-or-scripting-language/

https://nedbatchelder.com/blog/201803/is_python_interpreted_or_compiled_yes.html

https://towardsdatascience.com/memory-management-in-python-6bea0c8aecc9