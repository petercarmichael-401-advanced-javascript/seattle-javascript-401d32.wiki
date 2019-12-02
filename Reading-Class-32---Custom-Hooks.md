# Building your own custom hooks
- This is an extremely important bit of logic to be able to do
- A custom hook is a JavaScript function with a name that starts with "use" and may call other Hooks
- Custom Hooks subscribe to other hooks status, and allow them to return whatever you need.
- Naming custom hooks with use before the name is important so that violations of hooks can easily be checked. 