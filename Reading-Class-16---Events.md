# Events in Node.js

## Event Emitter
- Node.js has a built in module called Event Emitter
- This module allows you to program functionality into an event, and chain functions on that event, synchronously or asynchronously
- It is really fast but there are npm modules called 2 and 3 that claim to be even faster.
### .once & .on
- .once will trigger the emitter once and .on will trigger it every time the event happens
```js
const EventEmitter = require('events').EventEmitter;
const chatRoomEvents = new EventEmitter;

function userJoined(username){
  // Assuming we already have a function to alert all users.
  alertAllUsers('User ' + username + ' has joined the chat.');
}

// Run the userJoined function when a 'userJoined' event is triggered.
chatRoomEvents.on('userJoined', userJoined);

function login(username){
  chatRoomEvents.emit('userJoined', username);
}
```

## Removing event listeners
- This is done by the removeListener or the removeAllListeners methods built in.
- Note that the remove has to be function specific for the emitter, so it is best to use declared functions and not anonymous functions within your emitter class.

```js
const EventEmitter = require('events').EventEmitter;
const chatRoomEvents = new EventEmitter;

function displayMessage(message){
  document.write(message);
}

function userJoined(username){
  chatRoomEvents.on('message', displayMessage);
}

chatRoomEvents.on('userJoined', userJoined);
chatRoomEvents.removeListener('message', displayMessage);
```

