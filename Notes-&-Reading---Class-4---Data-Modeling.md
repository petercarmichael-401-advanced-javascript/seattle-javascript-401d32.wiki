# Class 4 - Data Modeling

## Data modeling is the process of taking real world data, and finding a correlation in a computer language.
- This is taking the data of your problem, and turning it into something javaScript can store and manipulate.
- Data types are;
- Objects, great for representing multiple types of differing data.
- Arrays, great for similar types of data
- Strings, good for representing organic language
- Numbers, representing things that require arithmetic operations
- Boolean, things with binary state(true, false, 0, 1)

## The process of data modeling is like a conversations
- It starts conceptually, then moves to a stated logic
- The output of data modeling, is known as a schema
- A schema is a title of anything, and has types of data structures specific to a problem

## Core Behaviors
- 4 behaviors, known as CRUD
- Create
- Read
- Update
- Delete

## Interfacing with our data
- What is our API?(application programming interface)
- The specific means in which data models interact with our persistence layer (whatever form of storage we are using)
- Often SQL db, mongoDb etc.
- Includes Normalization and Validations (How do we manipulate our data in a consistent way, and when should we remove things)

## Interface
```js
let categories = new Category();
categories.create({name:'Peter'}); // Create
categories.get(); // Read
categories.update(1, {name:'PeterC'}); // update
categories.delete(1); //Delete
```

## Our Persistence Layer
```js
class categories {
   constructor(schema) {
      this.schema = schema;
      this.data = [];
}

delete();
get();
update();
create();
```