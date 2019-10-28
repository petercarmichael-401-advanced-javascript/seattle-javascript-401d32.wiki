# Auth and Queues + Stacks

## Queues and Stacks

### Abstract Data Structures
- Only defined by its behaviour, not a specific implementation.

#### Stack: 
- a stack has the behavior: FILO (first in last out);
- whatever object is pushed onto the stack will be the last to be popped.
- push (adds an item to the stack)
- pop (removed an item from the stack)
- peek (look at what's in the stack)

### Queue
- Follow the reverse behavior: FIFO (First in first out)
- whatever object is enqueued into the queue will be the first item to be dequeued
- enqueued (adds an item to the rear of the queue)
- dequeue (removes an item from the front)

Request --> middleware --> response
```js
app.get('./users', requestTime, handleUsers)

```

### Auth
- Authentication: Who are you? 
- Authorization: Are you allowed to make that request? (based on authentication)

## Authentication:
- string based authentication:
- we have the user make a user object?
- username, password (sent to our service as encrypted strings) base64
- once it is received, we parse the string and decide if this is a new user, or an existing user.
- create a one way encrypted token, which the user can store and use to all auth requests.


