# Important Links

[Preparing for a Frontend Interview](https://learn.codevolution.dev/p/preparing-for-a-frontend-interview)

[ES2015+ cheatsheet](https://devhints.io/es6)

[LeetCode](https://leetcode.com/)

[Understanding package.json versioning](https://spfx-app.dev/understanding-packagejson-versioning)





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


    /* 
    given list of States and Counties
    */
    const countyByState = [
        {
            County: 'Autauga County',
            State: 'Alabama',
        },
        {
            County: 'Baldwin County',
            State: 'Alabama',
        },
        {
            County: 'Barbour County',
            State: 'Alabama',
        },
        {
            County: 'Bibb County',
            State: 'Alabama',
        },
        {
            County: 'Blount County',
            State: 'Alabama',
        },
        {
            County: 'Bullock County',
            State: 'Alabama',
        },
        {
            County: 'Butler County',
            State: 'Alabama',
        },
        {
            County: 'Calhoun County',
            State: 'Alabama',
        },
        {
            County: 'Chambers County',
            State: 'Alabama',
        },
        {
            County: 'Cherokee County',
            State: 'Alabama',
        },
        {
            County: 'Chilton County',
            State: 'Alabama',
        },
        {
            County: 'Choctaw County',
            State: 'Alabama',
        },
        {
            County: 'Clarke County',
            State: 'Alabama',
        },
        {
            County: 'Clay County',
            State: 'Alabama',
        },
        {
            County: 'Cleburne County',
            State: 'Alabama',
        },
        {
            County: 'Coffee County',
            State: 'Alabama',
        },
        {
            County: 'Colbert County',
            State: 'Alabama',
        },
        {
            County: 'Conecuh County',
            State: 'Alabama',
        },
        {
            County: 'Coosa County',
            State: 'Alabama',
        },
        {
            County: 'Covington County',
            State: 'Alabama',
        },
        {
            County: 'Crenshaw County',
            State: 'Alabama',
        },
        {
            County: 'Cullman County',
            State: 'Alabama',
        },
        {
            County: 'Dale County',
            State: 'Alabama',
        },
        {
            County: 'Dallas County',
            State: 'Alabama',
        },
        {
            County: 'DeKalb County',
            State: 'Alabama',
        },
        {
            County: 'Elmore County',
            State: 'Alabama',
        },
        {
            County: 'Escambia County',
            State: 'Alabama',
        },
        {
            County: 'Etowah County',
            State: 'Alabama',
        },
        {
            County: 'Fayette County',
            State: 'Alabama',
        },
        {
            County: 'Franklin County',
            State: 'Alabama',
        },
        {
            County: 'Geneva County',
            State: 'Alabama',
        },
        {
            County: 'Greene County',
            State: 'Alabama',
        },
        {
            County: 'Hale County',
            State: 'Alabama',
        },
        {
            County: 'Henry County',
            State: 'Alabama',
        },
        {
            County: 'Houston County',
            State: 'Alabama',
        },
        {
            County: 'Jackson County',
            State: 'Alabama',
        },
        {
            County: 'Jefferson County',
            State: 'Alabama',
        },
        {
            County: 'Lamar County',
            State: 'Alabama',
        },
        {
            County: 'Lauderdale County',
            State: 'Alabama',
        },
        {
            County: 'Lawrence County',
            State: 'Alabama',
        },
        {
            County: 'Lee County',
            State: 'Alabama',
        },
        {
            County: 'Limestone County',
            State: 'Alabama',
        },
        {
            County: 'Lowndes County',
            State: 'Alabama',
        },
        {
            County: 'Macon County',
            State: 'Alabama',
        },
        {
            County: 'Madison County',
            State: 'Alabama',
        },
        {
            County: 'Marengo County',
            State: 'Alabama',
        },
        {
            County: 'Marion County',
            State: 'Alabama',
        },
        {
            County: 'Marshall County',
            State: 'Alabama',
        },
        {
            County: 'Mobile County',
            State: 'Alabama',
        },
        {
            County: 'Monroe County',
            State: 'Alabama',
        },
        {
            County: 'Montgomery County',
            State: 'Alabama',
        },
        {
            County: 'Morgan County',
            State: 'Alabama',
        },
        {
            County: 'Perry County',
            State: 'Alabama',
        },
        {
            County: 'Pickens County',
            State: 'Alabama',
        },
        {
            County: 'Pike County',
            State: 'Alabama',
        },
        {
            County: 'Randolph County',
            State: 'Alabama',
        },
        {
            County: 'Russell County',
            State: 'Alabama',
        },
        {
            County: 'St. Clair County',
            State: 'Alabama',
        },
        {
            County: 'Shelby County',
            State: 'Alabama',
        },
        {
            County: 'Sumter County',
            State: 'Alabama',
        },
        {
            County: 'Talladega County',
            State: 'Alabama',
        },
        {
            County: 'Tallapoosa County',
            State: 'Alabama',
        },
        {
            County: 'Tuscaloosa County',
            State: 'Alabama',
        },
        {
            County: 'Walker County',
            State: 'Alabama',
        },
        {
            County: 'Washington County',
            State: 'Alabama',
        },
        {
            County: 'Wilcox County',
            State: 'Alabama',
        },
        {
            County: 'Winston County',
            State: 'Alabama',
        },
        {
            County: 'Aleutians East Borough',
            State: 'Alaska',
        },
        {
            County: 'Aleutians West Census Area',
            State: 'Alaska',
        },
        {
            County: 'Anchorage, Municipality of',
            State: 'Alaska',
        },
        {
            County: 'Bethel Census Area',
            State: 'Alaska',
        },
        {
            County: 'Bristol Bay Borough',
            State: 'Alaska',
        },
        {
            County: 'Denali Borough',
            State: 'Alaska',
        },
        {
            County: 'Dillingham Census Area',
            State: 'Alaska',
        },
        {
            County: 'Fairbanks North Star Borough',
            State: 'Alaska',
        },
        {
            County: 'Haines Borough',
            State: 'Alaska',
        },
        {
            County: 'Hoonah-Angoon Census Area',
            State: 'Alaska',
        },
        {
            County: 'Juneau, City and Borough',
            State: 'Alaska',
        },
        {
            County: 'Kenai Peninsula Borough',
            State: 'Alaska',
        },
        {
            County: 'Ketchikan Gateway Borough',
            State: 'Alaska',
        },
        {
            County: 'Kodiak Island Borough',
            State: 'Alaska',
        },
        {
            County: 'Lake and Peninsula Borough',
            State: 'Alaska',
        },
        {
            County: 'Matanuska-Susitna Borough',
            State: 'Alaska',
        },
        {
            County: 'Nome Census Area',
            State: 'Alaska',
        },
        {
            County: 'North Slope Borough',
            State: 'Alaska',
        },
        {
            County: 'Northwest Arctic Borough',
            State: 'Alaska',
        },
        {
            County: 'Petersburg Census Area',
            State: 'Alaska',
        },
        {
            County: 'Prince of Wales-Hyder Census Area',
            State: 'Alaska',
        },
        {
            County: 'Sitka, City and Borough of',
            State: 'Alaska',
        },
        {
            County: 'Skagway Borough, Municipality of',
            State: 'Alaska',
        },
        {
            County: 'Southeast Fairbanks Census Area',
            State: 'Alaska',
        },
        {
            County: 'Valdez-Cordova Census Area',
            State: 'Alaska',
        },
        {
            County: 'Wade Hampton Census Area',
            State: 'Alaska',
        },
        {
            County: 'Wrangell, City and Borough of',
            State: 'Alaska',
        },
        {
            County: 'Yakutat, City and Borough of',
            State: 'Alaska',
        },
        {
            County: 'Yukon-Koyukuk Census Area',
            State: 'Alaska',
        },
        {
            County: 'Apache County',
            State: 'Arizona',
        },
        {
            County: 'Cochise County',
            State: 'Arizona',
        },
        {
            County: 'Coconino County',
            State: 'Arizona',
        },
        {
            County: 'Gila County',
            State: 'Arizona',
        },
        {
            County: 'Graham County',
            State: 'Arizona',
        },
        {
            County: 'Greenlee County',
            State: 'Arizona',
        },
        {
            County: 'La Paz County',
            State: 'Arizona',
        },
        {
            County: 'Maricopa County',
            State: 'Arizona',
        },
        {
            County: 'Mohave County',
            State: 'Arizona',
        },
        {
            County: 'Navajo County',
            State: 'Arizona',
        },
        {
            County: 'Pima County',
            State: 'Arizona',
        },
        {
            County: 'Pinal County',
            State: 'Arizona',
        },
        {
            County: 'Santa Cruz County',
            State: 'Arizona',
        },
        {
            County: 'Yavapai County',
            State: 'Arizona',
        },
        {
            County: 'Yuma County',
            State: 'Arizona',
        },
        {
            County: 'Arkansas County',
            State: 'Arkansas',
        },
        {
            County: 'Ashley County',
            State: 'Arkansas',
        },
        {
            County: 'Baxter County',
            State: 'Arkansas',
        },
        {
            County: 'Benton County',
            State: 'Arkansas',
        },
        {
            County: 'Boone County',
            State: 'Arkansas',
        },
        {
            County: 'Bradley County',
            State: 'Arkansas',
        },
        {
            County: 'Calhoun County',
            State: 'Arkansas',
        },
        {
            County: 'Carroll County',
            State: 'Arkansas',
        },
        {
            County: 'Chicot County',
            State: 'Arkansas',
        },
        {
            County: 'Clark County',
            State: 'Arkansas',
        },
        {
            County: 'Clay County',
            State: 'Arkansas',
        },
        {
            County: 'Cleburne County',
            State: 'Arkansas',
        },
        {
            County: 'Cleveland County',
            State: 'Arkansas',
        },
        {
            County: 'Columbia County',
            State: 'Arkansas',
        },
    ];

    const getCounties = (state: string) => {
        return 'O(1)';
    };

    /*
    * should display list of counties
    */
    console.log(getCounties('Alaska'));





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
## Interface
## Inheritance and Types of Inheritance in JavaScript
## Filter function
## Sorting inside array of JSON
## Closure example
## Array function inside CONST
## Super keyword 
## CORS headers
## Event Bubbling and Capturing
* Event bubbling is the process which relates to the order in which event handlers are called when one element is nested inside a second element, and both elements have registered a listener for the same event. When child event is clicked it will click both child and parent event but if parent event is clicked it will only click parent event. It goes from bottom to top.
* Event capturing happens from top to bottom i.e. parent first clicked than child.
* Event capturing happens first than bubbling.
* Use capture is set to true to enable event capturing.



## Hoisting
Hoisting is a JavaScript mechanism where variables and function declarations are moved to the top of their scope before code execution.



## ES5 to ES6
## Call, Apply & Bind in JavaScript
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
