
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
* functional programming.
* imperative programming.
* procedural programming.
* object-oriented programming (OOP)

**Functional programming languages**

Functional programming languages are specially designed to handle symbolic computation and list processing applications. Functional programming is based on mathematical functions. Some of the popular functional programming languages include: Lisp, Python, Erlang, Haskell, Clojure, etc.


   **Advantages**

   * Bugs-Free Code − Functional programming does not support state, so there are no side-effect results and we can write error-free codes.

   * Efficient Parallel Programming − Functional programming languages have NO Mutable state, so there are no state-change issues. One can program "Functions" to work parallel as "instructions". Such codes support easy reusability and testability.

   * Efficiency − Functional programs consist of independent units that can run concurrently. As a result, such programs are more efficient.

   * Supports Nested Functions − Functional programming supports Nested Functions.

   * Lazy Evaluation − Functional programming supports Lazy Functional Constructs like Lazy Lists, Lazy Maps, etc.

   **Disadvantages**
   * Functional programming requires a large memory space. As it does not have state, you need to create new objects every time to perform actions.



**Imperative programming languages**
Imperative programming is a paradigm of computer programming where the program describes steps that change the state of the computer. Unlike declarative programming, which describes "what" a program should accomplish, imperative programming explicitly tells the computer "how" to accomplish it. Programs written this way often compile to binary executables that run more efficiently since all CPU instructions are themselves imperative statements.





**Procedural programming languages**
A procedural language is a type of computer programming language that specifies a series of well-structured steps and procedures within its programming context to compose a program. It contains a systematic order of statements, functions and commands to complete a computational task or program.

**Advantages**

* Procedural Programming is excellent for general-purpose programming
* The coded simplicity along with ease of implementation of compilers and interpreters
* A large variety of books and online course material available on tested algorithms, making it easier to learn along the way
* The source code is portable, therefore, it can be used to target a different CPU as well
* The code can be reused in different parts of the program, without the need to copy it
* Through Procedural Programming technique, the memory requirement also slashes
* The program flow can be tracked easily

**Disadvantages**

* The program code is harder to write when Procedural Programming is employed
* The Procedural code is often not reusable, which may pose the need to recreate the code if is needed to use in another application
* Difficult to relate with real-world objects
* The importance is given to the operation rather than the data, which might pose issues in some data-sensitive cases
* The data is exposed to the whole program, making it not so much security friendly


**Object-oriented programming (OOP) languages**
OOP is an approach to programming which recognizes life as we know it as a collection of objects, which work in tandem with each other to solve a particular problem at hand. The primary thing to know about OOP is encapsulation, which is the idea that each object which holds the program is self-sustainable, which means that all the components that make up the object are within the object itself. Now since each module within this paradigm is self-sustainable, objects can be taken from one program and used to resolve another problem at hand with little or no alterations.

**Advantages**

* Due to modularity and encapsulation, OOP offers ease of management
* OOP mimics the real world, making it easier to understand
* Since objects are whole within themselves, they are reusable in other programs

**Disadvantages**

* Object-Oriented programs tend to be slower and use up a high amount of memory
* Over-generalization
* Programs built using this paradigm may take longer to be created

***

# **Under the Hood**

Under the hood, Matlab stores all matrices as long vectors. When you ask for specific entries, it converts the (row,column) notation to a vector index and grabs that. That's why it's so easy to change the dimensions of vectors, as we'll see below. It's also the reason that we can extract values from a matrix two ways: using subscripts (row,column) and linear indices.

For example, say we want to list the elements of the array in sequence:

     A(1), A(2), A(3), A(4)
     ans =

          1


     ans =

          2


     ans =

          5


     ans =

         18

See the pattern? Matlab stores entries in what's called "column major" order. That is, when numbering indices, it goes down the first column, then the second column, then the third, etc., continuing to count. This is why we need to know the size of a matrix before we can convert subscripts to indices.

What's important about all of this is that we can treat any matrix in Matlab as a vector (one index) or an array (multiple indices), depending on which is more convenient. We'll see plenty of examples as we go along.

Final Note: Also, for completeness, we can go in reverse

     [ind_row,ind_col]=ind2sub(size(A),6)
     ind_row =

          2


     ind_col =

          3

(The brackets and vector on the left of the equals sign we'll explain later. Briefly, this is what we have to do when we ask Matlab to perform an operation and need to get more than one answer back.)


***


# **[References](https://github.com/CS2613-FA2021/journal-entries-KellyYao-NB/wiki/Matlab_References)**
***