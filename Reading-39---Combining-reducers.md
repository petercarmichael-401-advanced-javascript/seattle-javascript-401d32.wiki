If you have a very complex react app, you will want to split your reducing function into multiple functions. You can manage state independently this way.

The built in helper function called combineReducers() lets you take an object with values of different reducer functions and turns them into a single reducer function that you can pass to the store.

It is common in ES6 to use the shorthand combineReducers({ counter, todos )}. This is the same thing as writing it out the long way and gives the value of each to be the same as the key.