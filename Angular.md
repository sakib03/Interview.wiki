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
## JIT and AOT
## Promises and Promise vs Observable
## Reactive forms and Reactive vs Template Form
## Validation in Reactive Form and markAsTouched
## How to remove validation from Reactive Form
## Routing in Angular
## What is Pipe
## What is AppModule
**Structure of module.ts file:**
* > import { BrowserModule } from '@angular/platform-browser';  
* > import { NgModule } from '@angular/core';  
* > import { FormsModule } from '@angular/forms';  
* > @NgModule({  
* > > declarations: [  
* > > > AppComponent,  
* > > > HomeComponent,  
* > > > LoginComponent  
* > >  ],  
* > > imports: [  
* > > > BrowserModule,  
* > > > AppRoutingModule,  
* > > > FormsModule,  
* > > ],  
* > > providers: [AuthenticationService],  
* > > bootstrap: [AppComponent]  
* > Exports:[exports modules in case of custom modules]

Creating **shared modules** allows you to organize and streamline your code. You can put commonly used directives, pipes, and components into one **module** and then import just that **module** wherever you need it in other parts of your application.

Shared modules is used to share the components between modules. We will use

* > exports: [
* > > SharedComponent
* > ]

to export the component and then will import the modules which export this component into main module.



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
## Lazy loading in Angular
**Lazy loading** is the feature of angular which only loads the required javascript modules when a specific route is activated. We can create custom lazy loading modules for lazy loading component.

To **lazy load Angular** modules, use loadChildren (instead of component ) in your AppRoutingModule routes configuration as follows. content_copy const routes: Routes = [ { path: 'items', loadChildren: () => import('./items/items.



## What are Pure & Impure Pipes
* A pure pipe is only called when Angular detects a change in the value or the parameters passed to a pipe.
* An impure pipe is called for every change detection cycle no matter whether the value or parameter(s) changes.



## Auth Guard in Angular
**Auth-guard makes use of CanActivate** interface and it checks for if the user is logged in or not. If it returns true, then the execution for the requested route will continue, and if it returns false, that the requested route will be kicked off and the default route will be shown.