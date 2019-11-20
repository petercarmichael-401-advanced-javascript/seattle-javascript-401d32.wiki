## Props

### Component State
- this.state
- in labs 27/28 we used state to track a counter variable
- We want to consider component state, our source of truth for that components purpose
- Only the single component has access to this
#### Pros
- because of this we don't have to justify our state with other components
- other components are free to use whatever behavior they want
#### Cons
- whatever we do in our component is stuck there
- how can we communicate data between other components?

### Component Properties
- this.props
- a one way hierarchy of a glimpse into a parent components state values
- only a parent can pass values down into its children
- by using values placed similar to an attribute, children can see the state in context above them in the DOM tree


