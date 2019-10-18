# Class 5
## Mongo and NoSQL

## SQL vs NoSQL

- Pros and Cons of these two database types
## SQL
- SQL is relations, it works by creating tables, and then chains those tables together
- One universal language that all tables / dbs share (SQL)
- Cons: it cant be restrictive when we need things to change.
- It requires predetermined tables, and fields.
- This lets us do really powerful things, like JOINs.
## NoSQL
- No universal language
- More dynamic than SQL
- We can alter values and add properties to 'collections' (what mongo considers a table)
- We have to be careful about corrupting previous values. 

## Mongo
- Our NoSql flavor:
Mongo: ORM (Object Relational Mapping)
- to start
```js
$ mongod --dbpath (stands for mongo demon)
$ show dbs
$ show collections
$ use (database name)
$ npm install mongoose
```



