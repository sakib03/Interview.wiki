# Important Links

[React Interview Questions & Answers](https://github.com/sudheerj/reactjs-interview-questions)

[Top 50 React Interview Questions](https://medium.com/@duckyprogrammer/top-50-react-interview-questions-interviews-guide-4d1b555c1fdf)

[Interview Questions](https://arc.dev/developer-blog/reactjs-interview-questions/)

[React Lifecycle - Lifecycle of Components](https://www.w3schools.com/react/react_lifecycle.asp)

[When to useMemo and useCallback](https://kentcdodds.com/blog/usememo-and-usecallback)

[React redux-toolkit with Redux Saga](https://najm-eddine-zaga.medium.com/react-redux-toolkit-with-redux-saga-a1439075743d)

[The Complete Guide to Micro Frontend with React.js for 2022](https://dev.to/devsmitra/the-complete-guide-to-micro-frontend-with-reactjs-for-2022-36b2)





***





# YouTube Links

[React 18 Fundamentals Crash Course](https://www.youtube.com/watch?v=jLS0TkAHvRg&list=PLC3y8-rFHvwhuX4qGvFx-wPy_MEi6Jdp7&index=9&t=2602s)

[ReactJS Tutorial for Beginners](https://www.youtube.com/playlist?list=PLC3y8-rFHvwgg3vaYJgHGnModB54rxOk3)

[Advanced React Tutorials](https://www.youtube.com/playlist?list=PL7pEw9n3GkoUZX3e9lBbmQqdCpgAWYooz)

[React.js Deep Dive](https://www.youtube.com/playlist?list=PLxRVWC-K96b0ktvhd16l3xA6gncuGP7gJ)





***





# Common Question

## Why we use react?
## What are functional and class based component
## What are the lifecycle methods of React?
## What are Higher-Order components?
## What is the difference between state and props?
## What is the use of refs?
## What is Virtual DOM? How Virtual DOM works?
## What are Higher-Order components?
## Is it good to use setState() in componentWillMount() method?
## Why you can't update props in React?
## Can we change state inside render?
## What are the core principles of Redux?
## Can I dispatch an action in reducer?
## How to access Redux store outside a component?
You just need to export the store from the module where it created with **createStore()**. Also, it shouldn't pollute the global window object.

`store = createStore(myReducer);`

`export default store;`



## How to use connect() from React Redux?
## What is the purpose of "at" symbol in the Redux connect decorator?
## What is state value and what is properties value?
## What are the differences of GET / POST / PUT / DELETE?
## What is the different between typeScript & javaScript? 
## React inter view concepts
## Life cycle methods
## Redux and its concepts
## Middleware concept
## React app performance
## DOM - Documents over methods
## Reactjs
## Generator function
## Components
## Unit testing and its libraries
## Hooks
## Trouble shooting / Debugging the performance issue
## Type script files
## What is prevProps in useState?
## Can function be used to set a initial value of useState?
## How can you test a css selector in react? Used any library like react testing library?





***





# Logical Question

## On top of below sample code base, how do we achieve the following 2 items?

**(1). When user click on product Link, if user is not logged in, redirect to login page.**

**(2). After user is logged in, redirect user back to product page, and on product page display product that are in shopping cart of the user.**

// Please edit / comment in according area.

	var Router = ReactRouter;
	var Route = Router.Route, DefaultRoute = Router.DefaultRoute,Link=Router.Link, RouteHandler = Router.RouteHandler;

	var App = React.createClass({
	  mixins: [Router.State],
	  componentDidMount: function() {
	  },
	  render: function() {
		var name = this.getRoutes().reverse()[0].name;

		return (
		  <div>
			<ul>
				<li><Link to="product">product link</Link></li>    
				<li><Link to="login">login link</Link></li>    
			</ul>
			<RouteHandler key={name}/>
		  </div>
		);
	  }
	});
          
	var product = React.createClass({
		componentWillLeave: function(cb) {
		  console.log('product will leave');
		  setTimeout(cb, 1);
		},
		componentDidMount: function(cb) {
		  console.log('product will open');
		},
		render: function() {
			return (
			  <div>View 1 content yoo</div>
			);
		}          
	});
          
	var login = React.createClass({
		componentWillLeave: function(cb) {
		  console.log('login will leave');
		  setTimeout(cb, 1);
		},
		componentDidMount: function(cb) {
		  console.log('login will open');
		},
		render: function() {
			return (
			  <div>View 2 content</div>
			);
		}          
	});
    
	var routes = (
	  <Route name="app" path="/" handler={App}>
		<Route name="product" handler={product}/>
		<Route name="login" handler={login}/>
	  </Route>
	);

	Router.run(routes, function (Handler) {
	  React.render(<Handler/>, document.getElementById('app'));
	});
