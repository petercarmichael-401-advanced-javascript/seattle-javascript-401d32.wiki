Redux Thunk
- What is a thunk?
- thunk is a function that runs a subroutine.
- a function that calls another function after a costly operation.
- function currying.
- we can compose a function that uses other functions to compose something more complex.
- Redux uses actions(basic objects) to modify state.
- if we need to run any logic before those actions are dispatched, we need to turn our action creators into curried functions
