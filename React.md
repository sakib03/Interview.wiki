# Important Links

[React Interview Questions & Answers](https://github.com/sudheerj/reactjs-interview-questions)

[Top 50 React Interview Questions](https://medium.com/@duckyprogrammer/top-50-react-interview-questions-interviews-guide-4d1b555c1fdf)

[Interview Questions](https://arc.dev/developer-blog/reactjs-interview-questions/)

[React Lifecycle - Lifecycle of Components](https://www.w3schools.com/react/react_lifecycle.asp)

[When to useMemo and useCallback](https://kentcdodds.com/blog/usememo-and-usecallback)

[React PrevProps & PrevState in Functional Based Components](https://heymanishjain.medium.com/react-prevprops-prevstate-in-functional-based-components-b4eb13698111)

[How to Debug React Code: Tips and Tricks for Developers](https://www.turing.com/kb/how-to-debug-react#understanding-react-fundamentals)

[Optimizing performance in a React app](https://blog.logrocket.com/optimizing-performance-react-app/)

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

## Can we change state inside render?
You can move logic to componentDidMount. Render is to just render UI. No business logic. It will handle event and delegate to state.



## Can function be used to set a initial value of useState?
[Using functions as the Initial State in the useState() Hook in React](https://medium.com/@jscodelover/using-functions-as-the-initial-state-in-the-usestate-hook-in-react-7069cdfcc6ed#:~:text=Function%20as%20initialState&text=%7D-,In%20the%20code%20above%2C%20we're%20using%20the%20useState(),a%20server%20and%20returns%20it.).

To use a function as the initial state, we simply pass the function to the useState() hook instead of a primitive value. In the code above, we're using the useState() hook to create a state variable called data.



## How can you test a css selector in react? Used any testing library like react testing library?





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
