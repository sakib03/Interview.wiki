# Common Question

## Observables and real time examples
A sequence of event that arrive asynchronously over time. It is an http response that arrives asynchronously. We have to convert the data into an array, then the data is provide only to the component that subscribe to this array



## Child and Parent Component
**Parent to Child Component**

Use @Input() decorator in child and use the same property name using property binding syntax. Bind the property name in html inside child component tag of parent component then pass the same property name in child using @Input

**Child to Parent Component**

Child to Parent is event communication, we need to assign eventEmitter class to the variable that use to create custom event and use @output to that variable in child component and emit event from child then pass that variable in the parent html by calling a function with $event parameter and create that function in parent

**@VIEWCHILD : ViewChild allows a parent component to access a child component's content. This is handy when we want to call a child component's function or reference its properties.**

We should use it inside ngAfterViewInit.

Used for DOM manipulation and passing data from child to parent.

When you are using @Input(), for every change the ngOnChanges() will be called which may causes more noise. Using ViewChild() Property decorator that configures a view query. The change detector looks for the first element or the directive matching the selector in the view DOM. If the view DOM changes, and a new child matches the selector, the property is updated. So ViewChild() will not create such noise and is the prefer way over @Input().



## Interceptor in Angular
Interceptor is used between api calls and angular. It is inject using @Injectable in the class in which we implements HttpInterceptor, in which it provides a intercept method which receives request as parameter and passes the request to the processing pipeline.



## How we will call a unique parameter at single place when we need it all API calling from angular
## How to call child method from parent in Angular
## What is package.json and angular.json
## What is Angular CLI and how it works
## How bootstrap can include in Angular project
## What is Lint
## Authentication in Angular
## JIT and AOT
## Promises and Promise vs Observable
## Reactive forms and Reactive vs Template Form
## Validation in Reactive Form and markAsTouched
## How to remove validation from Reactive Form
## Routing in Angular
## What is Pipe
## What is AppModule
## How to communicate between two components with no parent-child relationship?
## AsyncPipe 
## Lifecycle hooks
## Angular Directives
## Dependency Injection
## Directives and how to create custom directives in Angular
## How routing works in Angular
## Data binding in Angular and types of data binding
## JWT authentication and parameter used
## Subject in Angular
## CanActivate vs CanActivateChild
## Services in Angular
## What does @injectable does in services? Is it compulsory?
## Entry components
## Call API parallelly in Angular
## Can we have multiple HTTP Interceptors in Angular - yes