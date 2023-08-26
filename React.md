# YouTube Links

### Codevolution

[ReactJS Tutorial for Beginners](https://www.youtube.com/playlist?list=PLC3y8-rFHvwgg3vaYJgHGnModB54rxOk3)

[React Redux Tutorial](https://www.youtube.com/playlist?list=PLC3y8-rFHvwheJHvseC3I0HuYI2f46oAK)

[React Router Tutorial](https://www.youtube.com/playlist?list=PLC3y8-rFHvwjkxt8TOteFdT_YmzwpBlrG)

[React Hook Form Tutorials](https://www.youtube.com/playlist?list=PLC3y8-rFHvwjmgBr1327BA5bVXoQH-w5s)

[React Testing Tutorial](https://www.youtube.com/playlist?list=PLC3y8-rFHvwirqe1KHFCHJ0RqNuN61SJd)

[React Native Tutorial](https://www.youtube.com/playlist?list=PLC3y8-rFHvwhiQJD1di4eRVN30WWCXkg1)

[Next.js Tutorial for Beginners](https://www.youtube.com/playlist?list=PLC3y8-rFHvwgC9mj0qv972IO5DmD-H0ZH)

### Other

[Advanced React Tutorials](https://www.youtube.com/playlist?list=PL7pEw9n3GkoUZX3e9lBbmQqdCpgAWYooz)

[React.js Deep Dive](https://www.youtube.com/playlist?list=PLxRVWC-K96b0ktvhd16l3xA6gncuGP7gJ)





***





# Component Lifecycle

[Interview Questions](https://arc.dev/developer-blog/reactjs-interview-questions/)

![React Component Life Cycle](https://user-images.githubusercontent.com/17613831/206842625-5a76f028-67df-40f6-baee-93ebcf7a7f53.png)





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
