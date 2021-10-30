## Syntax and semantics
___You need to learn how to code in the language to use it.___
___The basics are useful, but are there some handy aspects that are unique to the language? Or are___
___there some aspects that can be too easily abused?___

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


***
## [References](https://github.com/CS2613-FA2021/journal-entries-KellyYao-NB/wiki/JavaScript-Reference)

***

## Lesson and Learnt when doing assignment
no1 error: For Q3, cannot find module 'xmlhttprequest'

solution: npm install xmlhttprequest