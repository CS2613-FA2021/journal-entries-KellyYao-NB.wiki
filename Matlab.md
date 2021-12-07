
***

# **Syntax and semantics**

MATLAB environment behaves like a super-complex calculator. You can enter commands at the >> command prompt.

MATLAB is an interpreted environment. In other words, you give a command and MATLAB executes it right away.


Type a valid expression, And press ENTER. When you click the Execute button, or type Ctrl+E, MATLAB executes it immediately and the result returned is −

    >> 3^2
    ans =
    9

    >> 7/0
    ans =
    Inf

Semicolon (;) indicates end of statement. 

    >> x=3;
    >> y=x+5
    y =
     8
The percent symbol (%) is used for indicating a comment line. 

    >> x=9 % assign the value 9 to x
    x =
     9


## **Naming Variables**
Variable names consist of a letter followed by any number of letters, digits or underscore.
MATLAB is case-sensitive.

## **Variables**

In MATLAB environment, every variable is an array or matrix.
You can assign variables in a simple way. For example, it creates a 1-by-1 matrix named x and stores the value 3 in its element. 

     x = 3	       % defining x and initializing it with a value

Please note that −

Once a variable is entered into the system, you can refer to it later.

Variables must have values before they are used.

When an expression returns a result that is not assigned to any variable, the system assigns it to a variable named ans, which can be used later.

**Creating Vectors**

A vector is a one-dimensional array of numbers. MATLAB allows creating two types of vectors −

**Row vectors**

Row vectors are created by enclosing the set of elements in square brackets, using space or comma to delimit the elements.

For example,

     r = [7 8 9 10 11]
MATLAB will execute the above statement and return the following result −

     r =
     
        7    8    9   10   11 

**Column vectors**

Column vectors are created by enclosing the set of elements in square brackets, using semicolon(;) to delimit the elements.

     c = [7;  8;  9;  10; 11]


**Creating Matrices**

A matrix is a two-dimensional array of numbers.

In MATLAB, a matrix is created by entering each row as a sequence of space or comma separated elements, and end of a row is demarcated by a semicolon. For example, let us create a 3-by-3 matrix as −

     m = [1 2 3; 4 5 6; 7 8 9]
MATLAB will execute the above statement and return the following result −

     m =
            1              2              3       
            4              5              6       
            7              8              9 

***



# **Data Types**

MATLAB does not require any type declaration or dimension statements. Whenever MATLAB encounters a new variable name, it creates the variable and 
allocates appropriate memory space.

If the variable already exists, then MATLAB replaces the original content with new content and allocates new storage space, where necessary.

For example,

     Total = 42
The above statement creates a 1-by-1 matrix named 'Total' and stores the value 42 in it.

**Data Types Available in MATLAB**
MATLAB provides 15 fundamental data types. Every data type stores data that is in the form of a matrix or array. The size of this matrix or array is a minimum of 0-by-0 and this can grow up to a matrix or array of any size.

The following table shows the most commonly used data types in MATLAB −

     Data Type & Description

     int8     8-bit signed integer
	
     uint8     8-bit unsigned integer
	
     int16     16-bit signed integer
	
     uint16     16-bit unsigned integer
	
     int32     32-bit signed integer
	
     uint32     32-bit unsigned integer
	
     int64     64-bit signed integer
	
     uint64     64-bit unsigned integer
	
     single     single precision numerical data
	
     double     double precision numerical data
	
     logical     logical values of 1 or 0, represent true and false respectively
	
     char     character data (strings are stored as vector of characters)

     cell array     array of indexed cells, each capable of storing an array of a different dimension and data type
	
     structure     C-like structures, each structure having named fields capable of storing an array of a different dimension and data type
	
     function handle     pointer to a function
	
     user classes     objects constructed from a user-defined class
	
     java classes     objects constructed from a Java class

Example
Create a script file with the following code −

     str = 'Hello World!'
     n = 2345
     d = double(n)
     un = uint32(789.50)
     rn = 5678.92347
     c = int32(rn)
When the above code is compiled and executed, it produces the following result −

     str = Hello World!
     n =  2345
     d =  2345
     un = 790
     rn = 5678.9
     c =  5679

**Data Type Conversion**
MATLAB provides various functions for converting, a value from one data type to another. The following table shows the data type conversion functions −

     Function	Purpose
     char	Convert to character array (string)
     int2str	Convert integer data to string
     mat2str	Convert matrix to string
     num2str	Convert number to string
     str2double	Convert string to double-precision value
     str2num	Convert string to number
     native2unicode	Convert numeric bytes to Unicode characters
     unicode2native	Convert Unicode characters to numeric bytes
     base2dec	Convert base N number string to decimal number
     bin2dec	Convert binary number string to decimal number
     dec2base	Convert decimal to base N number in string
     dec2bin	Convert decimal to binary number in string
     dec2hex	Convert decimal to hexadecimal number in string
     hex2dec	Convert hexadecimal number string to decimal number
     hex2num	Convert hexadecimal number string to double-precision number
     num2hex	Convert singles and doubles to IEEE hexadecimal strings
     cell2mat	Convert cell array to numeric array
     cell2struct	Convert cell array to structure array
     cellstr	Create cell array of strings from character array
     mat2cell	Convert array to cell array with potentially different sized cells
     num2cell	Convert array to cell array with consistently sized cells
     struct2cell	Convert structure to cell array

**Functions**

A function is a group of statements that together perform a task. In MATLAB, functions are defined in separate files. The name of the file and of the function should be the same.

Functions operate on variables within their own workspace, which is also called the local workspace, separate from the workspace you access at the MATLAB command prompt which is called the base workspace.

Functions can accept more than one input arguments and may return more than one output arguments.

Syntax of a function statement is −

     function [out1,out2, ..., outN] = myfun(in1,in2,in3, ..., inN)
Example
The following function named mymax should be written in a file named mymax.m. It takes five numbers as argument and returns the maximum of the numbers.

Create a function file, named mymax.m and type the following code in it −

     function max = mymax(n1, n2, n3, n4, n5)

     %This function calculates the maximum of the
     % five numbers given as input
     max =  n1;
     if(n2 > max)
        max = n2;
     end
     if(n3 > max)
        max = n3;
     end
     if(n4 > max)
        max = n4;
     end
     if(n5 > max)
        max = n5;
     end
The first line of a function starts with the keyword function. It gives the name of the function and order of arguments. In our example, the mymax function has five input arguments and one output argument.

The comment lines that come right after the function statement provide the help text. These lines are printed when you type −

     help mymax
MATLAB will execute the above statement and return the following result −

This function calculates the maximum of the five numbers given as input
You can call the function as −

     mymax(34, 78, 89, 23, 11)
MATLAB will execute the above statement and return the following result −

     ans = 89

**Anonymous Functions**

An anonymous function is like an inline function in traditional programming languages, defined within a single MATLAB statement. It consists of a single MATLAB expression and any number of input and output arguments.

You can define an anonymous function right at the MATLAB command line or within a function or script.

This way you can create simple functions without having to create a file for them.

The syntax for creating an anonymous function from an expression is

     f = @(arglist)expression
Example
In this example, we will write an anonymous function named power, which will take two numbers as input and return first number raised to the power of the second number.

Create a script file and type the following code in it −

     power = @(x, n) x.^n;
     result1 = power(7, 3)
     result2 = power(49, 0.5)
     result3 = power(10, -10)
     result4 = power (4.5, 1.5)
When you run the file, it displays −

     result1 =  343
     result2 =  7
     result3 =  1.0000e-10
     result4 =  9.5459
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
**Function definition**
A function definition is really the same as a non-function definition, and a function name does not have to be used in a function call. A function is just another kind of value, though the printed form is necessarily less complete than the printed form of a number or string.

Examples:

`> piece`

`#<procedure:piece>`

`> substring`

`#<procedure:substring>`

A function definition can include multiple expressions for the function’s body. In that case, only the value of the last expression is returned when the function is called. The other expressions are evaluated only for some side-effect, such as printing.

Examples:

`(define (bake flavor)`

  `(printf "preheating oven...\n")`

  `(string-append flavor " pie"))`
 
`> (bake "apple")`

`preheating oven...`

`"apple pie"`


Racket programmers prefer to avoid side-effects, so a definition usually has just one expression in its body. It’s important, though, to understand that multiple expressions are allowed in a definition body, because it explains why the following nobake function fails to include its argument in its result:


`(define (nobake flavor)`

  `string-append flavor "jello")`
 

`> (nobake "green")`

`"jello"`

Within nobake, there are no parentheses around string-append flavor "jello", so they are three separate expressions instead of one function-call expression. The expressions string-append and flavor are evaluated, but the results are never used. Instead, the result of the function is just the result of the final expression, "jello".



***

# **Lesson and Learnt**

Add comments to a instructor provided program
![program with comments](https://github.com/CS2613-FA2021/journal-entries-KellyYao-NB/blob/main/A%20program%20example.png)

***

# **[References](https://github.com/CS2613-FA2021/journal-entries-KellyYao-NB/wiki/Matlab_References)**
***