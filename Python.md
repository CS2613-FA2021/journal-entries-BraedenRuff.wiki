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
