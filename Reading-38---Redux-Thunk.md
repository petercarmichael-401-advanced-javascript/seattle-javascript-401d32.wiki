One of the problems with redux, is that all the actions you dispatch are synchronous. This can be an issue for any app that isn't incredibly simple.

If you need to make calls to an API, you need to use the middleware that allows for asynchronous actions.

Redux thunk is middleware that allows you to return functions instead of action objects.

This is an incredibly useful tool which lets you create Redux applications with complex state, using APIs