# Hooks

## a greater preformant and purely function way of creating react components
- the idea of creating stateless JSX components and allow us to import React function meant for hooking into class React features.

```js
class Name extends React.Component {
   constructor() {
     this.state = {}
    }
   componentDidMount() {}
   render() {}
}
```
### but now...

```js
const Name = () => {
  const [state, setState] = useState()
  
  return( <h1></h1> )
}
```

## useState
- We now have to import the ability to use values like `this.state` (but is not the same);
- now we use getters and setters

## useEffect
- This is how we hook into lifecycle method / handling side effects
- Handles things like subscriptions
- handling events
- cleaning up side effectss


