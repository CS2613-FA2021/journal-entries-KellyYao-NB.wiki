## Syntax and semantics
___You need to learn how to code in the language to use it.___
___The basics are useful, but are there some handy aspects that are unique to the language? Or are___
___there some aspects that can be too easily abused?___

JavaScript (JS) is a lightweight, interpreted, or just-in-time compiled programming language with first-class functions. While it is most well-known as the scripting language for Web pages, many non-browser environments also use it, such as Node.js, Apache CouchDB and Adobe Acrobat. JavaScript is a prototype-based, multi-paradigm, single-threaded, dynamic language, supporting object-oriented, imperative, and declarative (e.g. functional programming) styles.

***

## Data Structures and Libraries
___The more you know about the different builtin___
___data types, and structures, and the standard and specialized libraries available in the language,___
___the more you can do with it.___

* **Four types of JavaScript values:**

> **numbers**

> integer, fractional numbers, Infinity, -Infinity, NaN

> **strings**

> ``Down on the sea``
> `"Lie on the ocean"`
> `'Float on the ocean'`
> Backtick-quoted strings, usually called template literals, can do a few more tricks. Apart from being able to span lines, they can also embed other values.

> ``half of 100 is ${100 / 2}``
> When you write something inside ${} in a template literal, its result will be computed, converted to a string, and included at that position. The example produces “half of 100 is 50”.

> **Booleans**

> `console.log(NaN == NaN)`
> `// → false`

> **undefined values**

> There are two special values, written **null** and **undefined**, that are used to denote the absence of a meaningful value. They are themselves values, but they carry no information.

> **Summary**

> Such values are created by typing in their name (true, null) or value (13, "abc"). You can combine and transform values with operators. We saw binary operators for arithmetic (+, -, *, /, and %), string concatenation (+), comparison (==, !=, ===, !==, <, >, <=, >=), and logic (&&, ||), as well as several unary operators (- to negate a number, ! to negate logically, and typeof to find a value’s type) and a ternary operator (?:) to pick one of two values based on a third value


***


## Supported Paradigms
This is where you can really start to understand how you are supposed
to use the language. How have the basic building blocks been abstracted? Does the language
support object-oriented, functional, logical and/or procedural programming? Can you be
declarative, or imperative? Does it pass by value or by pointer/reference? Can you use dynamic
typing or just static typing, does it even have types? Does the language support polymorphism or
inheritance or some similar concepts, what about multiple inheritance?
![by Dr.Derek Austin](https://miro.medium.com/max/3033/1*Auy48pC39ps3AXEk-9WseA.png)

**JavaScript has been designed to combine a functional paradigm with a prototypical object-oriented paradigm.**
In functional programming, functions are first-class citizens, meaning that they are used as values. That is the most typical mark of functional programming in JavaScript. Look at this example that uses function as a value.
`const myFunction = function(event) {`

`  event.preventDefault();`

`};`

`// function is stored in the variable myFunction`

`document.getElementById('#turtleLink').addEventListener('click', myFunction);`

`// myFunction is used as an argument for addEventListener function`

**Procedural code uses procedures to manage its structure.**
A procedure is simply a set of actions run in a specific order that you are able to call repeatedly 
`const myProcedure = () => {`

`  const article = document.querySelector('article');`

`  let ArticleOffsetTop ;`

`  if(article !== undefined) {`

`    ArticleOffsetTop  = article.offetTop;`

`  }`

`  const mainMenu = document.querySelector('.MainMenu');`

`  let MainMenuClientHeight;`

`  if(mainMenu !== undefined) {`

`    MainMenuClientHeight = mainMenu.clientHeight;`

`  }`

`  const result = ArticleOffsetTop - MainMenuClientHeight;`

`  return result;`

`}`

**In object-oriented programming, we build objects that have a unique inner state that they expose through methods.**

`class myClass {`

`  constructor(myValue) {`

`  	this.myValue = myValue;`

`  }`

`  myMethod() {`

`    this.myValue = this.myValue.toUpperCase();`

`  }`

`};`

``

`const myObject = new myClass('turtle');`

`myObject.myMethod();`

`console.log(myObject.myValue);`

`// => 'TURTLE'`


***

## Under the Hood
Do you use the language to script or program? How is it interpreted, compiled,
built into executables etc. How does the language manage memory? Do you have direct access
to memory through the language? How good is the language at interfacing with other languages,
or programs written in other languages, or hardware?

The first thing you need to know about this language is that all the code you write gets executed within an environment called the “execution context.” Let’s dig into this, because it is fundamental to understanding JavaScript at a deeper level.

**Execution Context Creation**
The first thing the JavaScript engine creates before it starts to execute code is the “global execution context.” Once this gets created, a parser scans every single line of your code, looking for variables and functions. Basically, it takes a look at the things you want to use and sets aside memory space for each of them, allowing you to invoke functions and variables prior to their declaration
**Functions**
Functions have a particular behavior in regard to the execution context. 
![function](https://gorillalogic.com/wp-content/uploads/2019/08/image6-300x151.png)

Right after the creation phase, the execution phase is triggered. In this phase, each function invocation creates a new execution context, and each context is placed one on top of the other in what’s called the “execution stack.” Whichever one is on top is the one that’s currently running. 

![execution stack](https://gorillalogic.com/wp-content/uploads/2019/08/image5.png)

Each new context will have its own space for variables and functions, which means it will go through the creation phase and then execute the code line by line within the function. If it happens to find another function invocation, the execution of the current function stops, and another execution context gets created on top of that, starting a new cycle.

When the function on top of the stack finishes, it gets “popped off” the stack; then, the next function gets executed, and the process is repeated until it gets to the global execution context at the bottom of the stack.

**Execution Context and Variable Environment**

Basically, a variable environment is where the variables live and how they relate to each other in memory. 

Let’s analyze the following code and its output:

![code sample](https://gorillalogic.com/wp-content/uploads/2019/08/image2-300x219.png)

![output](https://gorillalogic.com/wp-content/uploads/2019/08/image7-300x62.png)

the first thing that gets created is the “global execution context,” and all functions and variables like the one declared in line 12 are put into memory. Then, the execution phase starts, and the variable declared in line 12 gets a value of “1.”

When the execution hits the invocation of the “function first()”, a new execution context gets created for that function, and the variable declared in line 7 will be put into this new context variable environment.

Even though the variables declared have the same name, they are unique in memory because each of them was defined within different execution contexts. That’s why the output looks like it does.

***
## [References](https://github.com/CS2613-FA2021/journal-entries-KellyYao-NB/wiki/JavaScript-Reference)

***

## Lesson and Learnt when doing assignment
no1 error: For Q3, cannot find module 'xmlhttprequest'

solution: npm install xmlhttprequest