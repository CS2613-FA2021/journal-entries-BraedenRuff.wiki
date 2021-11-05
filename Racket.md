# Syntax and Semantics

Racket is built around the evaluation of expressions.

Racket uses 5 different categories of words: variables, constants, primitives, definitions, and expressions. 

A variable is something like x, that refers to a value that can be changed and referenced later. 

A constant is a value such as true (#t), false (#f), 3, "hello", 1.22, etc.

A primitive is an operation such as addition, and subtraction.

A definition has 3 parts: 1) the keyword define. 2) the variable that you can call later that will do the expression 3) the expression that you would like to set to the variable.

An expression can be many things, it could just be a variable, it could be a constant, it could be a primitive and then more expressions, it could be a variable and some more expressions.

(https://home.adelphi.edu/~siegfried/cs270/270rl6.html)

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

Each racket file must start with #lang racket at the top. Every racket expression can be evaluated such that the expression is either a value, or another expression of any two expressions. A value is either a number, a string, a characer, or a boolean. (https://docs.racket-lang.org/htdp-langs/beginner.html)

Not that large of a library, but for the commonly used methods you can import a library using require, or write one yourself. Racket supports all paradigm usage. The syntax is simple and regular which makes it easy to understand, and so you can focus on application. 

# References

https://home.adelphi.edu/~siegfried/cs270/270rl6.html

https://cs.wellesley.edu/~cs251/s20/topics/racket.html 

https://docs.racket-lang.org/reference/booleans.html

https://docs.racket-lang.org/htdp-langs/beginner.html