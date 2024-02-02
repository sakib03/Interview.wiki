# Important Links

[LeetCode](https://leetcode.com/)

[Preparing for a Frontend Interview](https://learn.codevolution.dev/p/preparing-for-a-frontend-interview)

[JavaScript Interview Questions & Answers](https://github.com/sudheerj/javascript-interview-questions)

[ECMAScript Features - ES2015/ES6 to ES2023/ES14](https://github.com/sudheerj/ECMAScript-features)

[ES2015+ cheatsheet](https://devhints.io/es6)

[JavaScript Design Patterns](https://www.patterns.dev/#patterns)

[Understanding package.json versioning](https://spfx-app.dev/understanding-packagejson-versioning)

[What are Pure Functions and Side Effects in JavaScript?](https://blog.greenroots.info/what-are-pure-functions-and-side-effects-in-javascript)

[JavaScript Theory: Promise vs Observable](https://medium.com/javascript-everyday/javascript-theory-promise-vs-observable-d3087bc1239a)

[Javascript: call(), apply() and bind()](https://medium.com/@omergoldberg/javascript-call-apply-and-bind-e5c27301f7bb)

[Introduction to Object Oriented Programming in JavaScript](https://www.geeksforgeeks.org/introduction-object-oriented-programming-javascript/?ref=lbp)





***





# YouTube Links

[JavaScript Fundamentals Crash Course](https://www.youtube.com/watch?v=XIOLqoPHCJ4)

[Advanced JavaScript Crash Course](https://www.youtube.com/watch?v=R9I85RhI7Cg)

[Asynchronous JavaScript Crash Course](https://www.youtube.com/watch?v=exBgWAIeIeg)

[10 JavaScript Features to Know for React/Vue/Angular](https://www.youtube.com/watch?v=-Z0i100x0mc)

[JavaScript Algorithms and Data Structures](https://www.youtube.com/playlist?list=PLC3y8-rFHvwjPxNAKvZpdnsr41E0fCMMP)





***





# next-gen-js-summary

**In this module, I provided a brief introduction into some core next-gen JavaScript features, of course focusing on the ones you'll see the most in this course. Here's a quick summary!**



## let & const

**let and const basically replace var . You use let instead of var and const instead of var if you plan on never re-assigning this "variable" (effectively turning it into a constant therefore).**

[Read more about let](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/let)

[Read more about const](https://developer.mozilla.org/enUS/docs/Web/JavaScript/Reference/Statements/const)



## ES6 Arrow Functions

**Arrow functions are a different way of creating functions in JavaScript. Besides a shorter syntax, they offer advantages when it comes to keeping the scope of the this keyword (see [here](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions#No_binding_of_this)).**

Arrow function syntax may look strange but it's actually simple.

    function callMe(name) { 
       console.log(name);
    }

which you could also write as:

    const callMe = function(name) {
       console.log(name);
    }

becomes:

    const callMe = (name) = {
       console.log(name);
    }

**Important:**

When having **no arguments**, you have to use empty parentheses in the function declaration:

    const callMe = () = { 
       console.log('Max!');
    }

When having **exactly one argument**, you may omit the parentheses:

    const callMe = name = { 
       console.log(name);
    }

When **just returning a value**, you can use the following shortcut:

    const returnMe = name = name

That's equal to:

    const returnMe = name = { 
       return name;
    }

[Read more](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions)



## Exports & Imports

In React projects (and actually in all modern JavaScript projects), you split your code across multiple JavaScript files - so-called modules. You do this, to keep each file/module focused and manageable.

To still access functionality in another file, you need `export` (to make it available) and `import` (to get access) statements.

You got two different types of exports: **default** (unnamed) and **named** exports:

**default** => `export default ...;` 

**named** => `export const someData = ...;` 

You can import **default exports** like this:

`import someNameOfYourChoice from './path/to/file.js';` 

Surprisingly, `someNameOfYourChoice` is totally up to you.

**Named exports** have to be imported by their name:

`import { someData } from './path/to/file.js';` 

A file can only contain one default and an unlimited amount of named exports. You can also mix the one default with any amount of named exports in one and the same file.

When importing **named exports**, you can also import all named exports at once with the following syntax:

`import * as upToYou from './path/to/file.js';` 

`upToYou` is - well - up to you and simply bundles all exported variables/functions in one JavaScript object. For example, if you `export const someData = ...` (`/path/to/file.js`) you can access it on `upToYou` like this: `upToYou.someData`.



## Classes

Classes are a feature which basically replace constructor functions and prototypes. You can define blueprints for JavaScript objects with them. 

Like this:

    class Person {
       constructor () {
          this.name = 'Max';
       }
    }

    const person = new Person();
    console.log(person.name); _// prints 'Max'_

In the above example, not only the class but also a property of that class (=> `name`) is defined. They syntax you see there, is the "old" syntax for defining properties. In modern JavaScript projects (as the one used in this course), you can use the following, more convenient way of defining class properties:

    class Person {
       name = 'Max';
    }

    const person = new Person();
    console.log(person.name); _// prints 'Max'_

You can also define methods. Either like this:

    class Person {
       name = 'Max';
       printMyName () {
          console.log(this.name); _// this is required to refer to the class!_
       }
    }

    const person = new Person();
    person.printMyName();

Or like this:

    class Person {
       name = 'Max';
       printMyName = () = {
          console.log(this.name);
       }
    }

    const person = new Person();
    person.printMyName();

The second approach has the same advantage as all arrow functions have: The `this` keyword doesn't change its reference.

You can also use **inheritance** when using classes:

    class Human {
       species = 'human';
    }

    class Person extends Human {
       name = 'Max';
       printMyName = () = {
          console.log(this.name);
       }
    }

    const person = new Person();
    person.printMyName();
    console.log(person.species); _// prints 'human'_



## Spread & Rest Operator

The spread and rest operators actually use the same syntax: `...`

Yes, that is the operator - just three dots. It's usage determines whether you're using it as the spread or rest operator.

**Using the Spread Operator:**

The spread operator allows you to pull elements out of an array (=> split the array into a list of its elements) or pull the properties out of an object. Here are two examples:

    const oldArray = [1, 2, 3];
    const newArray = [...oldArray, 4, 5]; _// This now is [1, 2, 3, 4, 5];_

Here's the spread operator used on an object:

    const oldObject = {
       name: 'Max'
    };
    const newObject = {
       ...oldObject,
       age: 28
    };

`newObject` would then be

    {
       name: 'Max',
       age: 28
    }

The spread operator is extremely useful for cloning arrays and objects. Since both are **reference types (and not primitives)**, copying them safely (i.e. preventing future mutation of the copied original) can be tricky. With the spread operator you have an easy way of creating a (shallow!) clone of the object or array. 



## Destructuring

Destructuring allows you to easily access the values of arrays or objects and assign them to variables.

Here's an example for an array:

    const array = [1, 2, 3];
    const [a, b] = array;
    console.log(a); _// prints 1_
    console.log(b); _// prints 2_
    console.log(array); _// prints [1, 2, 3]_

And here for an object:

    const myObj = {
       name: 'Max',
       age: 28
    }
    const {name} = myObj;
    console.log(name); _// prints 'Max'_
    console.log(age); _// prints undefined_
    console.log(myObj); _// prints {name: 'Max', age: 28}_

Destructuring is very useful when working with function arguments. Consider this example:

    const printName = (personObj) => {
       console.log(personObj.name);
    }
    printName({name: 'Max', age: 28}); _// prints 'Max'_

Here, we only want to print the name in the function but we pass a complete person object to the function. Of course this is no issue but it forces us to call personObj.name inside of our function. We can condense this code with destructuring:

    const printName = ({name}) => {
       console.log(name);
    }
    printName({name: 'Max', age: 28}); _// prints 'Max'_)

We get the same result as above but we save some code. By destructuring, we simply pull out the `name` property and store it in a variable/ argument named `name` which we then can use in the function body.





***





# Notes

## What is ECMAScript?
**ECMAScript** is a Standard for scripting languages such as **JavaScript**, JScript, etc. It is a trademark scripting language specification. **JavaScript** is a language based on **ECMAScript**. A standard for scripting languages like **JavaScript**, JScript is **ECMAScript**.


## What are the difference between var, let & const?
**var** declarations are globally scoped or function scoped while **let and const** are block scoped. **var** variables can be updated and re-declared within its scope; **let** variables can be updated but not re-declared; **const** variables can neither be updated nor re-declared. They are all hoisted to the top of their scope.


## What are the new features introduced in ES6?
* Let & Const
* Template Strings
* Spread & Rest Operator
* Default Function Parameter
* Arrow Functions
* Object Literals
* Destructuring of Arrays & Objects
* Class Syntax
* Class Inheritance
* Generators (Used when function needs a pause – function* and yield & .next())


## What are the DataTypes in JavaScript?
JavaScript is a **dynamic type language**, means you don't need to specify type of the variable because it is dynamically used by JavaScript engine.

**Data types** that are known as **primitive** values in **JavaScript** are numbers, strings, booleans, null, undefined. Objects such as functions and arrays are referred to as **non-primitive** values. The fundamental difference between **primitives and non-primitives** is that **primitives** are immutable and **non-primitives** are mutable.


## What are the Operators in JavaScript?
* Arithmetic Operators: + - * /
* Assignment Operators: = += -+ *= /=
* Comparison Operators: == === != !== > >= < <=
* Logical Operators: && ||
* Modulus: %
* Increment/Decrement: ++Prefix Postfix++
* Ternary Operator: Condition ? True : False


## What are the Loops in JavaScript?
* While, Do While & For Loop
* break; keyword to break the loop
* continue; keyword to continue the loop


## What are the Scopes in JavaScript?
* Local Scope (Variable created inside a function)
* Global Scope (Variable created outside a function)
* Block Scope (Variable created in a block {})


## What are the ways to create an Array in JavaScript?
* var variable = [];
* var variable = new Array();


## What are the ways to create an Object in JavaScript?
* var variable = {};
* var variable = new Object();
* var variable = Object.create();


## What are the Number Methods in JavaScript?
* toExponential()
* toFixed()
* toPrecision()

> Global JavaScript Methods For Converting Variables to Numbers:
* ParseInt()
* ParseFloat()
* Number()

> Number Properties:
* MAX_VALUE : Returns the largest number possible in JavaScript
* MIN_VALUE : Returns the smallest number possible in JavaScript
* POSITIVE_INFINITY : Represents infinity (returned on overflow)
* NEGATIVE_INFINITY : Represents negative infinity (returned on overflow)
* NaN : Represents a "Not-a-Number" value


## What are the String Methods in JavaScript?
* IndexOf(string, position)
* lastIndexOf(string, position)
* search(string)
* slice(start, end)
* substring(start, end)
* substr(start, length)
* replace(old, new)
* toUpperCase()
* toLowerCase()
* concat()
* trim()
* padStart()
* padEnd()
* charAt(index)
* charCodeAt(index)
* split(separator)


## What are the Array Methods in JavaScript?
* join(separator)
* pop()
* push(“”)
* shift()
* unshift(“”)
* splice(0,0,””)
* concat()
* slice()
* sort()
* reverse()

> Array Iteration Methods:
* forEach()
* map()
* filter()
* reduce()
* every()
* some()
* indexOf()
* lastIndexOf()
* find()
* findIndex()

[Read more](https://www.w3schools.com/js/default.asp)





***





# Logical Question

## Print number pattern
## Print star patterns
## Print pyramid
## Write own map function
## Write own filter function
## Remove nested array from an array and Print all values in one array
## Convert TypeScript to JavaScript
## Given two strings, return true if they are anagrams of one another
## Given a string, reverse each word in the sentence

	var string = "Welcome to this Javascript Guide!";

	// Output becomes !ediuG tpircsavaJ siht ot emocleW
	var reverseEntireSentence = reverseBySeparator(string, "");

	// Output becomes emocleW ot siht tpircsavaJ !ediuG
	var reverseEachWord = reverseBySeparator(reverseEntireSentence, " ");

	function reverseBySeparator(string, separator) {
		return string.split(separator).reverse().join(separator);
	}



## Remove duplicate elements

	// ES6 Implementation
	var array = [1, 2, 3, 5, 1, 5, 9, 1, 2, 8];

	Array.from(new Set(array)); // [1, 2, 3, 5, 9, 8]



## How would you use a closure to create a private counter?

	function counter() {
		var _counter = 0;
			// return an object with several functions that allow you
			// to modify the private _counter variable
			return {
				add: function(increment) { _counter += increment; },
				retrieve: function() { return 'The counter is currently at: ' + _counter; }
			}
	}

	// error if we try to access the private variable like below
	// _counter;

	// usage of our counter function
	var c = counter();
	c.add(5); 
	c.add(9); 

	// now we can access the private variable in the following


## Write a function for the following
**Question**

`const finalResult = plus(9).minus(2).plus(4).plus(3).minus(5).getResult(); // result  9`

**Answer**

    function plus(x) {
        let res = x;
        function add(val){
            res += val;
            return this;
        }
        function sub(val){
            res -= val;
            return this;
        }
        function getResult() {
            return res;
        }
        return {
            plus: add,
            minus: sub,
            getResult: getResult,
        };
    }



## Write a function for the following
**Question**

    arr1=['ab','cd','ef']
    arr2=['af','ee','ef']

    /* compare those array and check the element are same or not
    result like // [yes,no,yes]
    because arr1[0] and arr2[0] have common 'a'
    arr1[2] and arr2[2] is common
    try to create solution the above problem */



## Write a function for the following
**Question**

![Question](https://github.com/sakib03/Interview/assets/17613831/982aac59-c6f7-4b63-ba10-7bc6dd0484c3)



## Write a function for the following
**Question**

![Question](https://github.com/sakib03/Interview/assets/17613831/c274f741-0213-4be1-b8a0-ebb3397c37e8)





***





# Code Question

**Question 1:**

    function a(){
		let a=10;
		let a=20;
		console.log(a);
	}
	a();

**Answer:** _Uncaught SyntaxError: Identifier 'a' has already been declared"_

**----------------------------------------------------------------------------------------------------**

**Question 2:**

    function a() {
		var x=1;
		{
			var x=2;
			console.log(x);
		}
		console.log(x);
	}
	a();

**Answer:** _// 2 2_

**----------------------------------------------------------------------------------------------------**

**Question 3:**

    function a(){
		let x=1;
		{
			let x=2;
			console.log(x);
		}
		console.log(x);
	}
	a();

**Answer:** _// 2 1_

**----------------------------------------------------------------------------------------------------**

**Question 4:**

    a={'1':1, '2':2};
	b={'1':1, '2':2};
	c=b;
	if(c==b) alert("i love ckn"); 
	if(c===b) alert("i hate ckn");

**Answer:** _// i love ckn // i hate ckn_

**----------------------------------------------------------------------------------------------------**

**Question 5:**

    a={'1':1, '2':2};
	b={'1':1, '2':2};

	if(a==b) alert("i love ckn"); 
	if(a===b) alert("i hate ckn");

**Answer:** _nothing_

**----------------------------------------------------------------------------------------------------**

**Question 6:**

    function abc() {
		var a = '10';
	}
	abc();
	console.log(a);

**Answer:** _Uncaught ReferenceError: a is not defined_

**----------------------------------------------------------------------------------------------------**

**Question 7:**

![Print ten times 10](https://github.com/sakib03/Interview/assets/17613831/79526bf1-33a1-487f-bc7c-4ffb36cba68e)


**Answer:** _Print ten times :- 10_





***





# Common Question

## Overloading and Overriding
## Getter and Setter in JavaScript
## Public, Private & Protected Modifiers
## Arrow Function
Basically in the Arrow function, this always represents the object in which the arrow function is defined. Arrow syntax automatically binds this to the surrounding code's context under the hood. In the Arrow function, it is not dependent on how they are invoked but it closes on the surrounding context.


## Interface
Are basically a specification identifying the related set of properties and methonds.
It can be used as a data type, where we identify a set of properties for a specific type.
It can be used by 'implements' keyword on a class, where we identify a feature set by declaring properties and methods, only declarations.

    export interface interfaceName {
        property: type;
        method(): type;
    }



## Inheritance and Types of Inheritance in JavaScript
## Filter function
## Sorting inside array of JSON
## What is closure and it's example
## Array function inside CONST
## Super keyword 
## CORS headers
## Event Bubbling and Capturing
* Event bubbling is the process which relates to the order in which event handlers are called when one element is nested inside a second element, and both elements have registered a listener for the same event. When child event is clicked it will click both child and parent event but if parent event is clicked it will only click parent event. It goes from bottom to top.
* Event capturing happens from top to bottom i.e. parent first clicked than child.
* Event capturing happens first than bubbling.
* Use capture is set to true to enable event capturing.



## Debounce
Debouncing is a strategy to prevent user to making multiple triggers on any event. A debounce function makes sure that your code is only triggered once per user input. For example, typing in search box, multiple click on save button, etc.
[Read more](https://www.geeksforgeeks.org/debouncing-in-javascript/)


## Hoisting
Hoisting is a JavaScript mechanism where variables and function declarations are moved to the top of their scope before code execution.



## ES5 to ES6
## AJAX call in JavaScript
## JavaScript promises reject vs throw
## What is process.stdout.write
`process.stdout.write` console in same line.



## Splice and slice
## Difference between BOM and DOM
## Difference between ViewState and SessionState
## Object.freeze() vs const
## Why is it, in general, a good idea to leave the global scope of a website as-is and never touch it?
Every script has access to the global scope, and if everyone uses the global namespace to define their variables, collisions will likely occur. Use the module pattern (IIFEs) to encapsulate your variables within a local namespace.



## What are the differences of GET / POST / PUT / DELETE?
## What is Execution Context?
## What are variable prototyping?
## What are object prototypes? What are difference between classes and prototypes? What are some potential problems that can arise when using prototypes?
## What are promises? What do the async/await keywords do? How do we work with promises without async/await keywords?
## How can we create a method such that every new array should be able to use it?
## JavaScript Shallow copy & Deep copy
Shallow Copy - When both the objects pointing same address in the memory.

Deep Copy - When both the objects are independent. Can be done by JSON.parse(JSON.stringify(object)); or lodash.cloneDeep(object);

[Read more](https://www.geeksforgeeks.org/what-is-shallow-copy-and-deep-copy-in-javascript/)



## JavaScript EventLoop
An event loop is something that pulls stuff out of the queue and places it onto the function execution stack whenever the function stack becomes empty.
The event loop is the secret by which JavaScript gives us an illusion of being multithreaded even though it is single-threaded.
[Read more](https://www.geeksforgeeks.org/what-is-an-event-loop-in-javascript/)



## Grunt vs Gulp vs Webpack
Grunt and Gulp are task runners, while Webpack is a module bundler. Task runners are basically used to automate tasks in a development process. Some of these tasks include compressing JS files, compiling Sass files, watching out for file changes, minifying files and auto-prefixing. Module bundlers take several modules of the application that each have dependencies and bundle them into static assets. Module bundlers perform the task of task runners, and take several steps further.

The more complex a tool is, the more difficult it is to use it. Being task runners, Gulp and Grunt offer features like code minification, CSS preprocessing, unit testing and a list of others.

Compared to Grunt or Webpack, Gulp is a lot easier to use. It is possible to start up a project using Gulp in a few minutes. Grunt, however, has less configuration hassle than Webpack.