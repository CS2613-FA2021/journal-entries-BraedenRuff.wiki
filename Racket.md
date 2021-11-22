# Syntax and Semantics

Racket is built around the evaluation of expressions.

Racket uses 5 different categories of words: variables, constants, primitives, definitions, and expressions. 

A variable is something like x, that refers to a value that can be changed and referenced later. 

A constant is a value such as true (#t), false (#f), 3, "hello", 1.22, etc.

A primitive is an operation such as addition, and subtraction.

A definition has 3 parts: 1) the keyword define. 2) the variable that you can call later that will do the expression 3) the expression that you would like to set to the variable.

An expression can be many things, it could just be a variable, it could be a constant, it could be a primitive and then more expressions, it could be a variable and some more expressions, a conditional and more expressions, etc.

(https://home.adelphi.edu/~siegfried/cs270/270rl6.html)

Expressions are wrapped in parentheses. Example of Racket syntax.
```Racket
;x will have the value 5
(define x 5)
;the result will be 10
(+ x 10)
;nesting expressions (pi*r^2)
(define radius 5)
(define Area
   (* (* radius radius) pi))
```

A conditional in Racket is made using the cond keyword and then square brackets for each expression. It will only evaluate until the first true expression, or it hits the else. If is the same, except doesn't require square brackets and only evaluates one conditional.

```Racket
(cond
   [false 1]
   [(< 50 60) 2] ;true here, returns 2
   [else 3] )
```

Each racket file must start with #lang racket at the top. Every racket expression can be evaluated such that the expression is either a value, or another expression. A value is either a number, a string, a symbol, or a character. A symbol is something like a list - '(), or a boolean - #f. (https://docs.racket-lang.org/htdp-langs/beginner.html)

Not that large of a library, but for the commonly used methods you can import a library using require, or write one yourself. Racket supports all paradigm usage. The syntax is simple and precise which makes it easy to understand, although hard to apply. A pro to this is there are fewer keystrokes when compared to other languages. A con is that it is quite different to other languages and hard to understand. Also, it isn't used often in commercial products anymore so real world utility is questionable.

# Data Structures and Libraries

Lists are one of the most common racket data structures. They are declared using a quote character followed by parentheses - '(). There are also many ways you can construct them such as for/list, the cons expression, or more uncommon ways such as se-path*/list used in the assignment. Constructing lists using cons is only efficient when adding to the front because it only has a reference at the front, therefore to add to the end it has to iterate through the entire list. The list in racket is a linked list data structure (https://alex-hhh.github.io/2019/02/racket-data-structures.html)

There are other data structures that are native to Racket, like queues, vectors, dictionaries, trees, maps, binary heaps, integer sets, hashes, and bit vectors. You may also import auxiliary data structures using the require keyword. For assignment 3, we used (require xml) to import the xml-xexpr expression which transforms xml data to list of lists. There are other libraries like Gregar, and MongoDB. You may also create your own data structures using the struct or class keywords, as well as given attributes and functions. set! (! suffix makes data mutable) is used to update objects.

The primitive data types are numbers, booleans, characters, and strings. Like C, strings are an array of characters with a \0 at the end. Racket supports many numbers like decimal, binary, octal, real, rational, and even complex. Booleans are recognized via #t or #f.

Racket is not as popular a language as others, so it has much less community support and external libraries when compared to Python or JavaScript. There is also very little mutation. However, it makes up for it with a large standard library.

# Supported Paradigms

Racket is a multi-paradigm language. It is primarily functional, but it supports imperative, logic, meta, modular, object-oriented and reflective programming. That means most the time you have trees of expressions and you map one value to another. They can be passed as arguments, bound to names, and returned just like any data type. To make larger functions, you combine smaller functions. Changing data is not really supported, it seeks to eliminate side effects that could cause a different result. A pro to this form of programming is that by restricting side effects, programs have fewer bugs and is therefore easier to debug and test.

Object oriented is supported using the class and struct keywords. Imperative is supported using an exclamation point suffix, or with #:mutable in classes/structs. Logic programming is supported using the racklog library. 

Racket is a dialect of Lisp and a descendant of Scheme. Racket is a pass-by-value language which meaning once you use the variable changing it won't affect the objects and expressions you already used it on. It is a dynamically typed language, meaning you do not declare the type when allocating memory. This makes it easier to work with but has the drawback of taking more memory than is strictly necessary. It does have types but it is resolved at runtime. You cannot add a string and an integer together for instance, unless you convert using a cast operation.

# Under the hood

To compile, Racket compiles every definition and expression into bytecode. The bytecode compiler applies all the standard optimizations. The default Racket, CS, builds on the Chez Scheme as its core virtual machine and is the faster version, however it is non-portable machine code. BC is portable and it is implemented using a compiler and runtime written in C with a garbage collector and a JIT. The performance of both types are about the same and if it is an issue it is typically involving the interaction with foreign libraries. (https://docs.racket-lang.org/guide/performance.html?q=compiler#%28tech._c%29)

For memory management, using the CS kernel, Racket values may be moved/garbage collected any time Racket code is ran. References are not retained. BC memory management allowed a way to directly cooperate with the memory manager using C code (using malloc). If a function is called from the Chez Scheme layer (and not the Racket wrapper), no objects are collected or moved unless stated, so references to Racket values across calls are safe. Using CS it is very difficult to directly access the memory directly. BC has two garbage collection options: 3m, the precise garbage collector, and CGC the conservative garbage collector. 

Racket is great for having the minimum notation required for the maximum precision. It is also great at making domain specific languages, which allow an unprecedented amount of control over the data, but is much harder and takes more time to develop. Its main use in the current software industry is making macros or other languages, but doesn't see that much use.

# References

https://home.adelphi.edu/~siegfried/cs270/270rl6.html

https://cs.wellesley.edu/~cs251/s20/topics/racket.html 

https://docs.racket-lang.org/reference/booleans.html

https://docs.racket-lang.org/htdp-langs/beginner.html

https://alex-hhh.github.io/2019/02/racket-data-structures.html

https://docs.racket-lang.org/guide/performance.html?q=compiler#%28tech._c%29