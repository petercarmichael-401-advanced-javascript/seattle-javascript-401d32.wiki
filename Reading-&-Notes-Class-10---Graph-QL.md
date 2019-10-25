# Graph QL

## Mongoose Virtuals:
- categories.virtual (a property we can add to our data that relates to another mongoose model)
- A virtual lets us populate a virtual field, that doesn't formally exist on our schema
- We can combine lifestyle hooks (pre, post) to take fields that match on separate models and associate them
- This is the equivalent of a SQL join with mongoose

## Graph QL
- This is an alternative to REST
- While REST has a huge list of endpoints and methods, GraphQL uses one endpoint and one method
- It lets the user specify exactly what they want.
- There is one route (GraphQL), that takes in a query(route) and data
- Set up a GraphQL schema, takes in a query, specify what data you want. This tries to resolve

![](https://miro.medium.com/max/1600/1*qpyJSVVPkd5c6ItMmivnYg.png)

- You can specify exactly what data you want returned. 
- It functions by letting developers specify a schema, which has a list of queries that can be performed on data, and their respective resolvers.
- A resolver is just whatever operations are needed to fulfill a query.

```js
type Query {
   people: [peopleTypes]
}
  {
     people: () => people.find();
  }
```
