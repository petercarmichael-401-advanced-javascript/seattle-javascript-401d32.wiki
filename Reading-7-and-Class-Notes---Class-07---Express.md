# Express
- Express is a framework, used to build HTTP powered APIs in Javascript.
- A framework is something that gives you a ton of code in the background, allowing you to perform complex things without a ton of code written.
- A library is a collection of functions and methods, but require much more to be written by the developer.
- A framework is more of a workflow than a ton of code that you see.
- Express is non opinionated. This means it doesn't really tell you what to do. It's not going to make decisions for you. It will give you access to what it has, and let you do the rest.
## Middleware
- This is a piece of technology that sits between the request and response.

## Function Currying
- A function that returns another function

```js
function myCurriedFunction(name){

    return function(greeting) {
      return `${greeting} ${name}`;
    }
}
```
