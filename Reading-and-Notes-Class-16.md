# Class 16 - Events

## Event Based Systems
- many things in js development are event based

```js
// Browser Event
document.addEventListener('DomContentLoaded', doSomething());

// jQuery is almost all event based
$('button').on('click', handleClick);

// REST methods adding a type of event listener
// Express
app.listen()
app.get('/images', handleFetch());
```
- All of these systems use the same series of things:
- When something happens --> to this specific thing --> do this specific action
- This is referred to as the observer pattern (a standard paradigm in CS)
- This paradigm is ...
- The subject maintains a list of dependencies called observers
### Publisher / Subscriber model
- This has an object that publishes events, and another object that subscribes to those events
- Neither object cares about the other objects context. Only the event subscriber and the action made are important.

## Node Events Module

- Is a library that deals specifically with the Pub / Sub design pattern.
- We can define a list of events that other services can subscribe to.

```js
// Getting access to the events library
const events = require('events')

// Instantiating a variable as an instance of that library
const eventEmitter = new events();

eventEmitter.on('Messages', () => {
  console.log('Hey a message was sent')
})

```
