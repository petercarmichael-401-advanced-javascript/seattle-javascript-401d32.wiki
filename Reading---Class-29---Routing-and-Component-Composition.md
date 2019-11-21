# Class 29

## Review
- contextual this:
```jsx
class myComponent extends React.Component {
    handleSubmit = () => {
       callAPI();
        }
    render() {
       return (
         <form onSubmit={this.handleSubmit}>
         </form>

```
## Routing and Component Composition
- When accessing browser files, we use a path to a specific file.
- we still want to include data about our app state in our URL.
- Problem in react, they are single page apps
- How can we bake our app state into our url, and have things work in React?
- We can conditionally render things using the URL.

```jsx
const RenderIf = (props) => props.condition ? props.children
//in another file
return (
   <RenderIF condition={document.location.pathname.includes
    ('about-me;'}>
   <AboutMe/>
   <RenderIf>
)
```
