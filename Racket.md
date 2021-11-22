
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




***

# **Supported Paradigms**



***

# **Under the Hood**




***

# **Lesson and Learnt**

Add comments to a instructor provided program
![program with comments](https://github.com/CS2613-FA2021/journal-entries-KellyYao-NB/blob/main/A%20program%20example.png)

***
