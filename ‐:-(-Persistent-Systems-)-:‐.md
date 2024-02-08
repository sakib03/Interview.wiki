# HTML

## How browser renders HTML and JS?
When the browser reads the HTML document, whenever it encounters an HTML element, it creates a JS object called a Node. Eventually, all html elements will be converted to a Node. After the browser has created nodes from the HTML document, it has to create a "tree-like" structure of these node objects.

Steps involved in HTML page rendering:
1. Construction of DOM
2. Construction of CSSOM
3. Construction of Render tree
4. Layout Phase
5. Painting Phase

[How does a Browser render a Webpage?](https://dev.to/anuradha9712/how-does-a-browser-render-a-webpage-2en8)


## HTML forms and elements
The `<form>` element is a container for different types of input elements, such as: text fields, checkboxes, radio buttons, submit buttons, etc.
All the different form elements are covered in this chapter: [HTML Form Elements](https://www.w3schools.com/html/html_form_elements.asp).


## Drag and Drop
Drag and drop is a very common feature. It is when you "grab" an object and drag it to a different location.
* [HTML Drag/Drop](https://www.w3schools.com/html/html5_draganddrop.asp)

Other HTML APIs:
* [HTML Geolocation](https://www.w3schools.com/html/html5_geolocation.asp)
* [HTML Web Storage](https://www.w3schools.com/html/html5_webstorage.asp)
* [HTML Web Workers](https://www.w3schools.com/html/html5_webworkers.asp)
* [HTML SSE](https://www.w3schools.com/html/html5_serversentevents.asp)


## Messaging API
The Messaging API lets you develop two-way communication between your service and LINE users.





***





# CSS

## Responsive vs Adoptive web page
**Responsive Design:**

In this design web designers design the user interface of a website in such a manner that whatever device you are using you can access comfortably web page. if we use a web page on the laptop then it splits into a large view but if you use the same web page on mobile then it synchronizes itself. web designers simply design it by using only HTML & CSS. designer works with the developer for a better user experience.

**Adaptive Design:**

In this design web designers design the user interface of a website in such a manner that it creates different layouts of the web page for the different devices. so based on the screen size of the device it loads the layout of the page. it creates the different layouts for different devices like screen size as for 320px, 480px, 760px, 960px, 1200px, 1600px. for different sizes of mobile screens, tablet screens, and many more devices it depicts the size of layouts of the screen and displays the content of the page. web designers have to work more because they have to develop six different pages.

[Difference between responsive design and adaptive design](https://www.geeksforgeeks.org/difference-between-responsive-design-and-adaptive-design/)

## Creating responsive template
## Basic CSS concepts: positioning, Units, CSS Grid, Flexbox
## Basic understanding of CSS pre-processors
## Nesting of style classes
## Check usages of Mixin and syntax.
## Common LESS/SCSS functions
## How to integrate LESS/SCSS with any application
## DOM manipulation, challenges & Shadow DOM
## Check experience on 3rd party libraries like Bootstrap, Materialize CSS, Tailwind etc.
### Check which version and features candidate is aware of?
### Using and customizing themes
### Typography support
### Mobile specific features and responsiveness





***





# JavaScript

## Datatypes, Variables and declaration
### Datatypes and type conversion
### Scope of a variable
### Scope, activation and concept of temporal dead zone.
### Closures, bound and free variables
## Strings, string manipulation and template literals
## DOM Manipulation using JS
## for-of, for-in loops, pros and cons
## Prototype chain 
## Classes
### Public and private
### Extend
### Static
## Arrays 
### Array manipulation
### Array functions
### Iteration, transformation, find, map, filter etc.
### Sorting
### Map, Set, WeakMap and WeakSet
## ES6 and beyond
### Usages of symbols
### Async and await
### For-await-of loop
### Modules in ES5 and ES6 respectively
### Named and default import, export
### Naming modules
### Destructuring: arrays, objects and nested
### Promises
### ES6 syntax, functions and operators
## Creating and parsing JSON
## Web Workers





***





# TypeScript

## Types and declarations
### What is Tuple type, what purpose it serves?
### Can check on usages of Enum, default and custom numbering
### What is the use case of unknown or never when we already have undefined and null.
### Use of ‘as’ operator
### How to do Type Assertion.
### Difference between readonly and const.
### Use cases of union type
### Use cases of intersection type
## Classes and accessors
### What are the different access modifiers?
### What is protected access modifiers?
### What is the default access modifier for method?
### What is the default access modifier for field?
## Abstract classes
## Common OOPS concepts and implementation
## Decorators: class, method, accessor, property and parameter decorators.
## Generics and usages of interfaces, what problem it solves.
### How to define optional properties
### Check if he is aware of using class and function as types in interface
### Indexable types
### How to extend interface, can I extend multiple interfaces in a class/interface.
## TypeScript compiler configurations
### How to exclude files from TypeScript compiler?
### How to enable SourceMap to be generated after compilation?
### Check understanding related module system and transpilation.





***





# React

## Props, state and immutability 
### What are props? What is State? 
### Usage of props 
### State keeping inside a class component - how? 
### State keeping inside a functional component - how? What newer hooks can be used? 
## Functional and class components 
### What are the factors that differentiate between the two? 
### Use cases for functional components Vs the class components? 
### What does ReactJS recommend between the two? 
### What problems are solved by using the functional components Vs using the class components in ReactJS? 
## Life cycle methods - enumerate all and ask for purpose of each. 
### What different Life Cycles methods can be implemented by a class component? 
### Mount and update life cycle method 
### Performance checks in update cycle 
## Enumerate all important hooks 
### Advantages of using ReactJS Hooks 
### Purpose of useState and how it's used 
### Purpose of useRef and how it's used 
### Purpose of useReducer 
### What is useEffect hook, how to configure it to run only once, how to use it for side effect optimization 
### Purpose of useContext hook and how to use it. 
### Purpose of useCallback hook and how to use it. 
### Purpose of useMemo hook and how to use it.
### Can I create a custom hook? If yes, then how? 
## State management 
### Pure function 
### Concepts of Action, Reducer and Store 
### Handling async call 
### Middleware 
## Routing and important modules 
## Data binding 
## Virtual and Actual DOM 
## Event handlers 
## HOC, Refs with class and functional component 
## What is prop drilling and how to avoid it? 
## Ask to elaborate how to make http calls 
### How to create http interceptors 
### Can I abort fetch API call? if yes, then how 
### How to send custom headers 
### Fetch API vs Axios. 
## Controlled and uncontrolled component 
## Form and Validation, check experience on any third-party library like Formica etc. 
## Unit testing, Jest and enzyme 
## Code splitting and bundle optimization
## Related modules like Redux-Saga and Redux-Thunk 
### How to setup Redux-Thunk 
### What is the use of Redux-Thunk? 
### What is the use of withExtraArgument function in Redux-Thunk? 
### How Thunk function helps in SSR 
## Server-side rendering and hydration concept





***





# Angular

## CLI features and operations
## Create library project, configure and lifecycle
## Bundle splitting and optimization 
## Configurations, angular.json, tsconfig.json files
## Modular angular architecture
## Unidirectional data flow
## Attribute and structural directives
## Component life cycle hooks
## RxJS, observables
### Unicasting and multicasting
### Subject and different types of subjects
### Common operators
### Understanding marble diagram
## Smart/application-level/container component vs dump/presentation component/pure component, division of responsibility and communication between container and presentation component.
## Template binding syntax and validation
## Reactive forms, validation and custom validator
## Change detection and ChangeDetectorRef
## Route guards, Pre-loads and lazy loading
## @viewChild and @contentChild decorators
## Dynamic components and ng-template
## @Host, @Hostbinding and exportAs
## State management using RxJS and NgRx
## Dependency injection and zones
## Development tools to analyze the production bundle
## Bundle optimization debugging tools
## Security features provided by Angular to avoid XSS type attacks
## Content Security Policy Support.
## Server-side rendering
### What is SSR, how to setup and what purpose it serves
### AOT vs SSR
### What if application has window, document and location?
### How to check if rendering environment is browser or server (isPlatformBrowser, isPlatformServer)
### What if a directive uses ElementRef, will it work with SSR if not then alternate?
### How static, navigation and data requests work in SSR
## Unit testing and related modules
### How and why to mock a service?
### What is test runner, what purpose it serves?
### What is Protractor?
### How to mock a component input and output?
### Which utility is used to create Angular testing module?
### Which method is used to create and Angular component under test?
### Difference between unit, integration and E2E tests.
### Common best practices while writing unit test cases?
### How to check coverage?
### What are the configs to enforce minimum % of code coverage? And how to configure it?
### How to mock a module?
### How to test async service?





***





# NFRs

## Years of Experience

    • We expect minimum 2 Years of HTML, CSS, JavaScript and Angular experience, at any level of the expertise
    • Pure JavaScript project experience should NOT be counted or mixed with other technologies
    • In Absolute terms, candidate should have been involved in writing Angular code for continuous 
    or in-patches for a minimum of 2 years
    • At 2 years – Beginner’ Grade, Between 2-6 – ‘Intermediate’ Grade, 6+ - ‘Expert’ Grade
    • For Angular: At 1 years – Beginner’ Grade, Between 2-3 – ‘Intermediate’ Grade, 3+ - ‘Expert’ Grade


## Type of Experience

    • The only experience that counts is a ‘Hands-on’ and ‘Hands-down’ programming experience
    • Candidate’s minimum experience is expected to be on the hands-on programming skills
    • Theoretical and/or generic understanding of the experience is not useful
    • Proof-of-Concept type of experience is not useful and should not be counted as a hands-on 
    programming experience


## Types of Projects and Applications Built

    • Is the project based on MVC and component-based framework/libraries?
    • How complex the application is? (Refer the section “Complexity of the Applications” below to 
    judge complexity)
    • What other libraries/modules being used?
    • Does it require to setup custom build or integration with existing system?
    • Does it have components or portion to be developed as re-usable library as NPM or Web 
    Components.


## Complexity of the Applications

    • See the ‘Types of Projects and Applications Built’ section to judge the quality of the project/s
    • What has been done to handle application performance.
    • What has been done to minimize load time
    • What has been done to load large or complex data.
    • What has been done to minimize coupling between DOM and JS code.
    • Does the application provide PWA support? 
    • What aspects of PWA are supported?
        o Service Workers
        o Background Sync
        o Application Manifest
        o Web Push Notification
        o Caching/Offline Support
        o Media API
    • Does the application use different types of Browser APIs - Caching, LocalStorage, WebRTC, 
    Geolocation? Etc., refer the link for other APIs (https://developer.mozilla.org/enUS/docs/Web/API)
    • Other possible parameters to judge the complexity –
        o Lines of Code (Loc)
        o Number of modules and components created
        o Type of libraries or component used/rendered
        o Interaction with other related software pieces of the projects
        o Coverage of unit testing and tools used.


## Project Outcome

    • Was the project for a product company?
    • What the project customer facing OR an internal Proof-of-Concept type project?
    • Is project deployed for real-life product OR customers?
    • Number of knowns users/customers/subscribers to the project/application
    • Is the project available on GitHub OR any similar pubic repository as an Open Source?
    • How is the application’s quality on –
        o Performance
        o Scaling
        o Security
        o Accessibility


## Front-End Best Practices, Tools and Ecosystem

    • How to bundle and host application
        o Experience on web servers
        o Understanding and benefits of CDNs
        o Understanding of proxy and reverse proxy
    • Experience on writing Webpack scripts
        o Tree shaking
        o Dev server
        o Babel transpilation
        o Loaders
        o Build mode and environment
    • Understanding of Gulp and grunt scripts
    • Understanding of NodeJS concepts
    • Experience of designing application data architecture, unidirectional data flow vs event bus, 
    inter component communication
    • Experience with webserver and optimization
        o Different type of Caching methodology
        o Compression
        o Reverse proxy
    • Experience on optimization and delivery
        o Different type of Caching methodology
        o Bundle and data compression
    • Understanding of web application performance constraints
        o Best practices
    • Understanding of SPA performance constraints
        o Tools and methods of analysis
        o Drill down the problem areas
        o Understanding of relation between DOM element attributes and JS properties
        o Memory leak vs memory bloat
    • Understanding of common security vulnerabilities and solutions
        o Understanding of XSS 
        o Understanding of CSRF
        o Understanding of API and Token security policy
        o Understanding of CORS
        o Content Security Policy
        o Subresource integrity with CDN and use of `require-sri-for` header
        o HTTP Strict Transport Security (HSTS)
        o HTTP Public Key Pinning (HPKP)
        o Experience of using any JavaScript vulnerability scanner


## Blog, Vlogs, Articles, Online Presence

    • Has candidate been publishing his/her blogs?
    • Has candidate been publishing any vlogs?
    • Has s/he published any articles?
    • Can the candidate become a JS role-model for other team members?
