To set up create-react-app, run the following code in your terminal, one directory up from where you want the project to live. Make sure you have 5.2 or higher in Node.js.
```
$ create-react-app project-name
```
Start react server using ```npm start```

What does create-react install? A folder structure and dependencies

## JSX:
JSX produces React “elements” eg:
```
const name = 'Aneel';
const element = <h1>Hello, {name}</h1>; // curly braces not str interpolation
```

You can put any valid JavaScript expression inside the curly braces in JSX, even function calls

JSX is actually closer to JavaScript, not HTML, so there are a few key differences to note when writing it:
className is used instead of class for adding CSS classes, as class is a reserved keyword in JavaScript.
Properties and methods in JSX are camelCase – onclick will become onClick.
Self-closing tags must end in a slash – e.g. `<img />`

We split JSX over multiple lines for readability, also recommend wrapping it in parentheses

Don’t put quotes around curly braces when embedding a JavaScript expression in an attribute. You should either use quotes (for string values) or curly braces (for expressions), but not both in the same attribute.

If a tag is empty, you may close it immediately with />, like XML

Using JSX is not mandatory for writing React. Under the hood, it’s running createElement, which takes the tag, object containing the properties, and children of the component and renders the same information

These two examples are identical:
```
const element = (
  <h1 className="greeting">
    Hello, world!
  </h1>
);

const element = React.createElement(
  'h1',
  {className: 'greeting'},
  'Hello, world!'
);
```

React.createElement() performs a few checks to help you write bug-free code but essentially it creates an object like this:
```
// Note: this structure is simplified
const element = {
  type: 'h1',
  props: {
    className: 'greeting',
    children: 'Hello, world!'
  }
};
```

Elements are what components are “made of”
Applications built with just React usually have a single root DOM node <div id="root"></div>

Render:
To render a React element into a root DOM node, pass both to ReactDOM.render():
```
const element = <h1>Hello, world</h1>;
ReactDOM.render(element, document.getElementById('root'));
```

React elements are immutable. Once you create an element, you can’t change its children or attributes
In practice, most React apps only call ReactDOM.render() once

React DOM compares the element and its children to the previous one, and only applies the DOM updates necessary to bring the DOM to the desired state.

Even though we create an element describing the whole UI tree on every tick, only the text node whose contents has changed gets updated by React DOM.

Conceptually, components are like JavaScript functions. They accept arbitrary inputs (called “props”) and return React elements describing what should appear on the screen.

The simplest way to define a component is to write a JavaScript function:
```
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}
```

Equivalent to:
```
class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}
```

Elements can also represent user-defined components:
const element = <Welcome name="Sara" />;
When React sees an element representing a user-defined component, it passes *JSX ATTRIBUTES* to this component as a single object. We call this object “props”.
```
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}

const element = <Welcome name="Sara" />;
ReactDOM.render(
  element,
  document.getElementById('root')
);
```

1. We call ```ReactDOM.render()``` with the ```<Welcome name="Sara" />``` element.
2. React calls the Welcome component with ```{name: 'Sara'}``` as the props.
3. Our Welcome component returns a ```<h1>Hello, Sara</h1>``` element as the result.
4. React DOM efficiently updates the DOM to match ```<h1>Hello, Sara</h1>```.

Note: Always start component names with a capital letter.
React treats components starting with lowercase letters as DOM tags. For example, <div /> represents an HTML div tag, but <Welcome /> represents a component and requires Welcome to be in scope.

Components can refer to other components in their output

Whether you declare a component as a function or a class, it must never modify its own props
All React components must act like pure functions with respect to their props.

## React for beginners

render() method, the only required method in a class component, which is used to render DOM nodes.

React DOM render() method to render the App class we created into the root div in our HTML.
```
ReactDOM.render(<App />, document.getElementById('root'));
```

Almost everything in React consists of components, which can be class components or simple components.

The other type of component in React is the simple component, which is a function. This component doesn’t use the class keyword

A class component must include render(), and the return can only return one parent element.

Let’s compare a simple component with a class component:

Simple Component:
```
const SimpleComponent = () => { 
    return <div>Example</div>;
}
```
Class Component:
```
class ClassComponent extends Component {
    render() {
        return <div>Example</div>;
    }
}
```

## State:
You should always use keys when making lists in React, as they help identify each list item

With props, we have a one way data flow, but with state we can update private data from a component

You can think of state as any data that should be saved and modified without necessarily being added to a database – for example, adding and removing items from a shopping cart before confirming your purchase.

To retrieve the state, we’ll get this.state.characters using the same ES6 method as before. To update the state, we’ll use this.setState(), a built-in method for manipulating state


References: 
Getting Started with React – An Overview and Walkthrough - https://www.taniarascia.com/getting-started-with-react