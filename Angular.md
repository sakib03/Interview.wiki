# Important Links

[Angular Interview Questions](https://www.interviewbit.com/angular-interview-questions/)

[ANGULAR EVOLUTION – VERSION 1 TO VERSION 9 | VERSION UPDATES](https://www.teclogiq.com/blog/angular-evolution-version1-to-version8/)

[Angular History](https://www.ngdevelop.tech/angular/history/)





***





# Common Question

## What are the benefits of using Angular?
## Architecture of Angular Application
## Lifecycle hooks of component and directives
## What are the basic parts of an Angular application?
## Difference between Constructor and ngOnInit
## Template variables
## Loading strategies in angular(forRoot,forChild)
## AOT and JIT compilation
## AUTH guard
## How to pass common header for each http request
## How we can set validators to input control
## Custom validation to controls(setValidators/clearValidators (update value and validity)
## Hot and cold observables
## Content projection
## How to set server value to input field
## What is [(ngModel)] used for?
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

By intercepting the HTTP request, we can modify or change the value of the request.



## How we will call a unique parameter at single place when we need it all API calling from angular
## How to call child method from parent in Angular
## What is package.json and angular.json
* **package.json** file locates in project root and contains information about your web application. The main purpose of the file comes from its name package, so it'll contain the information about npm packages installed for the project.
* **angular.json** file locates at the root level of an **Angular** workspace provides workspace-wide and project-specific configuration defaults for build and development tools provided by the **Angular CLI**. Path values given in the configuration are relative to the root workspace folder.



## What is Angular CLI and how it works
## How bootstrap can include in Angular project
## What is Lint
**ng lint run the linting tool** on angular app code. It checks the code quality of angular project specified. It uses TSLint as default linting tool and uses the default configuration available in tslint.json fileLinting is the process of running a program that analyses your code for programmatic and stylistic errors. A Linting tool, or a linter, checks any potential errors in your code such as syntax errors, incorrectly spelled variable names, and many more. This can save time and help you write better code.



## Authentication in Angular
## Promises and Promise vs Observable
## Reactive forms in Angular
**Form controls** are the classes that hold the data values and the validations for every form elements.

**Form group** aggregates the value of each form control. If one elements validation is invalid whole form group will be invalid.

**patchValue() method will also set Formcontrol** values from a model but only for those which we have mentioned in the model. So,  it is not necessary to pass all the model info in patchValue() method.



## Reactive forms and Reactive vs Template Form
## Validation in Reactive Form and markAsTouched
## How to remove validation from Reactive Form
## Routing in Angular
## What is Pipe
## What is AppModule
**Structure of module.ts file:**

    import { BrowserModule } from '@angular/platform-browser';  
    import { NgModule } from '@angular/core';  
    import { FormsModule } from '@angular/forms';  
    @NgModule({  
       declarations: [  
          AppComponent,  
          HomeComponent,  
          LoginComponent  
       ],  
       imports: [  
          BrowserModule,  
          AppRoutingModule,  
          FormsModule,  
       ],  
       providers: [AuthenticationService],  
       bootstrap: [AppComponent]  
    Exports:[exports modules in case of custom modules]

Creating **shared modules** allows you to organize and streamline your code. You can put commonly used directives, pipes, and components into one **module** and then import just that **module** wherever you need it in other parts of your application.

Shared modules is used to share the components between modules. We will use

    exports: [
       SharedComponent
    ]

to export the component and then will import the modules which export this component into main module.



## How to communicate between two components with no parent-child relationship?
## AsyncPipe 



## Angular Directives
**Directives** can extend, change, modify the behavior of the DOM elements. 

**There are three types of directives:**

Components, Structural and Attribute directives.



## Dependency Injection
## Directives and how to create custom directives in Angular
## How routing works in Angular
## Data binding in Angular and types of data binding
## JWT authentication and parameter used
## Subject in Angular
Subject is a special type of Observable in RxJs Library in which we can send our data to other components or services. A Subject is like an Observable but can multicast to many observers which means subject is at the same time an Observable and an Observer.
 
**Here are some important points of subjects:**
* A Subject is a Special type of Observable that allows value to be multicasted to many Observers.
* Subject are like event emitters.
* No Initial Value.
* > subject = new Subject<datatype>();



## What is a Behavior Subject?
Behavior Subject is similar to subject but only difference is that we can set the initial value .
 
A variant of subject that requires initial value.

    const subject = new BehaviorSubject(0); // 0 is the initial value.



## Angular HttpClient
The **HttpClient** is an **Angular** module that allows your application to communicate with backend services over the HTTP protocol. You can perform all HTTP requests including GET, POST, PUT, PATCH and DELETE.



## Multicasting in Angular
In Angular, when we are using the HttpClient module to communicate with a backend service and fetch some data, after fetching the data, we can broadcast it to multiple subscribers, all in one execution. This task of responding with data to multiple subscribers is called multicasting. It is specifically useful when we have multiple parts of our applications waiting for some data. To use multicasting, we need to use an RxJS subject. As observables are unicast, they do not allow multiple subscribers. However, subjects do allow multiple subscribers and are multicast.



## CanActivate vs CanActivateChild
**Auth-guard makes use of CanActivate** interface and it checks for if the user is logged in or not. If it returns true, then the execution for the requested route will continue, and if it returns false, that the requested route will be kicked off and the default route will be shown.

**ProtectRoutes:**

As we learned about guarding routes with CanActivate, we can also protect child routes with the CanActivateChild guard. The CanActivateChild guard works similarly to the CanActivate guard, **but the difference is its run before each child route is activated**. We protected our admin feature module from unauthorized access, but we could also **protect child routes within our feature module**.



## Services in Angular
## What does @injectable does in services? Is it compulsory?
## Entry components
## Call API parallelly in Angular
## Can we have multiple HTTP Interceptors in Angular - yes
## Lazy loading in Angular
**Lazy loading** is the feature of angular which only loads the required javascript modules when a specific route is activated. We can create custom lazy loading modules for lazy loading component.

To **lazy load Angular** modules, use loadChildren (instead of component ) in your AppRoutingModule routes configuration as follows. 

> const routes: Routes = [ { path: 'items', loadChildren: () => import('./items/items.



## What are Pure & Impure Pipes
* A pure pipe is only called when Angular detects a change in the value or the parameters passed to a pipe.
* An impure pipe is called for every change detection cycle no matter whether the value or parameter(s) changes.
