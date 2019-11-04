# Class 15

## Recursion and Project Prep

- What is recursion? 
- It's a function that calls itself

```js
 while(current.next){
 current = current.next
}
```

- let's say we add a number

```js
function add(a,b) {
   if(b === 1) {
      return a + b;
   }

   return add(a +1, b -1);
}
```

A function for traversing a linked list

```js
function traverse(node){
    if (!node.next) {
       return node.value;
    }

    traverse(node.next);
}
```

