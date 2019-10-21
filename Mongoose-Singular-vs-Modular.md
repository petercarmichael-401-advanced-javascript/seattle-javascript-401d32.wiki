# Mongoose Singular
```js
schema = { name: type ... }
--> mongoose.schema() --> schema.find(), schema.findByID()
//
//
//
const mongooseSchema
class Category
get() = category.find
create() = category.save
update() = category.save
```

# Mongoose Modular
- 1. Define a schema, feed it to mongoose.schema
- 2. Define a model class, consumes a schema, uses the schema in its instance methods (get, create, etc) this.schema
- 3. Linking the model class with the respective schema: require Schema - require model class
```js
class category extends model class
constructor(){
super(schema)
}
```