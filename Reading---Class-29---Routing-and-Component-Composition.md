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
## Building Complex Apps
- Our apps are going to start to be filled with many more components
- We need to plan out how our apps are composed
- What is the purpose of my component?
- Display Data? If so, what data does it need and from where?
- Collecting from data. What sort of data does it need?
- Fetching from an API? When? On click? Right when it loads?
- Toggling or Changing component state?
- What is our app hierarchy?
- Is there any data that children depend on?
- What is the relationship between children?
- How are we justifying that relationship?
## It helps to think of your components as cards in a deck



     

