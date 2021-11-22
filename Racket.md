
***

# **Syntax and semantics**

Racket is a general purpose, multi-paradigm programming language in the Lisp/Scheme family.

> `#lang racket ; defines the language we are using`

> `;;; Comments`

> `;; Single line comments start with a semicolon`

> `#| Block comments`
>    `can span multiple lines and...`
>     `#|`
>        `they can be nested!`
>     `|#`
> `|#`



## **Primitive Datatypes and Operators**

`;;; Numbers`

`9999999999999999999999 ; integers`

`#b111                  ; binary => 7`

`#o111                  ; octal => 73`

`#x111                  ; hexadecimal => 273`

`3.14                   ; reals`

`6.02e+23`

`1/2                    ; rationals`

`1+2i                   ; complex numbers`

`;; Function application is written (f x y z ...)`

`;; where f is a function and x, y, z, ... are operands`

`;; If you want to create a literal list of data, use ' to stop it from`

`;; being evaluated`

`'(+ 1 2) ; => (+ 1 2)`

`;; Now, some arithmetic operations`

`(+ 1 1)  ; => 2`

`(- 8 1)  ; => 7`

`;;; Booleans`

` #t ; for true`

`#f ; for false -- any value other than #f is true`

`(not #t) ; => #f`

`(and 0 #f (error "doesn't get here")) ; => #f`

`(or #f 0 (error "doesn't get here"))  ; => 0`

`;;; Characters`

`#\A ; => #\A`

` #\λ ; => #\λ`

`;;; Strings are fixed-length array of characters.`

`"Hello, world!"`

`"Benjamin \"Bugsy\" Siegel"   ; backslash is an escaping character`

`;; Strings can be added too!`

`(string-append "Hello " "world!") ; => "Hello world!"`

`;; A string can be treated like a list of characters`

`(string-ref "Apple" 0) ; => #\A`

`;; format can be used to format strings:`

`(format "~a can be ~a" "strings" "formatted")`

`;; Printing is pretty easy`

`(printf "I'm Racket. Nice to meet you!\n")`

***



# **Data Structures and Libraries**

**Pairs (immutable)**

`;; `cons' constructs pairs, `car' and `cdr' extract the first`

`;; and second elements`

`(cons 1 2) ; => '(1 . 2)`

`(car (cons 1 2)) ; => 1`

`(cdr (cons 1 2)) ; => 2`



**Lists**

`;; Lists are linked-list data structures, made of `cons' pairs and end`

`;; with a `null' (or '()) to mark the end of the list`

`(cons 1 (cons 2 (cons 3 null))) ; => '(1 2 3)`

`;; `list' is a convenience variadic constructor for lists`

`(list 1 2 3) ; => '(1 2 3)`

`;; a quote can also be used for a literal list value`

`'(1 2 3) ; => '(1 2 3)`

`;; a quasiquote (represented by the backtick character) with commas `

`;; can be used to evaluate functions`

``(1 ,(+ 1 1) 3) ; => '(1 2 3)`



**Vectors**

`;; Vectors are fixed-length arrays`

`#(1 2 3) ; => '#(1 2 3)`

`;; Use `vector-append' to add vectors together`

`(vector-append #(1 2 3) #(4 5 6)) ; => #(1 2 3 4 5 6)`


**Sets**

`;; Create a set from a list`

`(list->set '(1 2 3 1 2 3 3 2 1 3 2 1)) ; => (set 1 2 3)`

`;; Add a member with `set-add'`

`;; (Functional: returns the extended set rather than mutate the input)`

`(set-add (set 1 2 3) 4) ; => (set 1 2 3 4)`

`;; Remove one with `set-remove'`

`(set-remove (set 1 2 3) 1) ; => (set 2 3)`

`;; Test for existence with `set-member?'`

`(set-member? (set 1 2 3) 1) ; => #t`

`(set-member? (set 1 2 3) 4) ; => #f`


**Hashes**

`;; Create an immutable hash table (mutable example below)`

`(define m (hash 'a 1 'b 2 'c 3))`

`;; Retrieve a value`

`(hash-ref m 'a) ; => 1`

`;; Retrieving a non-present value is an exception`

`; (hash-ref m 'd) => no value found`

`;; You can provide a default value for missing keys`

`(hash-ref m 'd 0) ; => 0`

`;; Use `hash-set' to extend an immutable hash table`

`;; (Returns the extended hash instead of mutating it)`

`(define m2 (hash-set m 'd 4))`

`m2 ; => '#hash((b . 2) (a . 1) (d . 4) (c . 3))`


***

# **Supported Paradigms**
* Functional
* Imperative
* Logic 
* Meta 
* Modular
* Object-Oriented
* Reflective

**Functional programming languages**

It focus more on the application of functions (also called procedures) to already-computed values in order to create new values. Mutation is present in Racket but is de-emphasized.

A Racket program is a sequence of definitions and expressions. When one runs a program, each of the expressions is evaluated in order, and the resulting values are printed in the Interactions window, one to a line. (All Racket values have a printed representation, though, as we will see, in some cases only a limited amount of information is printed.) The Interactions window then repeatedly offers an interactive prompt (>) which lets one enter more expressions and have them evaluated. This read-evaluate-print loop (REPL) is a common and useful feature of interpreters for functional programming languages.

The simplest expressions are just values. Here are some examples of Racket values.

`42`

`-1267650600228229401496703205376`

`22/7`

`3.14159`

Racket supports exact representation of unbounded integers and rational numbers. The approximation to pi in the fourth line above is an inexact number, equivalent to a double-precision floating point number. Inexact numbers, besides being produced when an exact rational representation is impossible, are useful when exact computations keep too many digits; there are functions to convert between exact and inexact representations. Many programming language introductions start with a "Hello, world!" program, but an equivalent Racket program is not particularly illustrative. It consists of a single expression made from a single string constant:

`"Hello, world!"`

An expression can also be the application of a pre-defined function (one provided by the Racket language) to a number of argument expressions. We construct such an application with an open parenthesis, followed by the name of the function, followed by the argument expressions separated by spaces, followed by a close parenthesis. Here’s an example, typed after the prompt (>) in the Interactions window, with the result shown:

`> (max 3 -2 4.1 1/3)`
`4.1`

This syntax is used for all function applications. Racket does not use infix notation for common arithmetic operations. + is a function that takes an arbitrary number of numerical arguments.

`> (* (+ 1 2 3) (- 4 5 6) (/ 7 8 9))`
`-49/12`


***

# **Under the Hood**




***

# **Lesson and Learnt**

Add comments to a instructor provided program
![program with comments](https://github.com/CS2613-FA2021/journal-entries-KellyYao-NB/blob/main/A%20program%20example.png)

***

# **[References](https://github.com/CS2613-FA2021/journal-entries-KellyYao-NB/wiki/Reference)**
***