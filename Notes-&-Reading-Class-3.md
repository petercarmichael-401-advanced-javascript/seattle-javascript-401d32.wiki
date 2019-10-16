## Class 3
## JS Event Loop

- Our Runtime is the v8 engine
- This provides our js with an eco system in which our code can execute.
- Built in is the JS event loop.
- This loop consists of a Call Stack and a Callback Queue
- If one function takes a long time to finish, and the other function relies on the data from another function, what do you do?
- V8 does asynchronous functions 

## Callbacks
- Design pattern function, requires something else to finish before it begins

`function callback() {`
   `console.log('callback!', data)`
`}`

`function doesABunch(callback){`
   `const data = fetch('www.google.com')`
   `cb(data);`
`}`

`doesABunch(callback);`

## Promises
- a special type of Function, created with a constructor;

`const longTask = (data) => new Promise((resolve, reject) => {`
     `//specify conditions that satisfy a pass / fail`
     `if (!data){`
       `reject('Uh ohhhh');`
             `}`
     `else {`
       `resolve(data);`
             `}`
`})`
`longTask(true){`
   `.then(data => console.log(data))`
   `.catch(e => console.warn(e));`
`}`

## Error First callbacks

`const errorFirst = (err, data) => {`
 `if (err) throw err;`
 `return data;`
`}`

