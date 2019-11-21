# Hash Tables and Mapping

## Hashing algorithm
- Takes an input, can be a string, number, etc...
- The algorithm is going to transform it into something else
- You can never access the original value after hashing it

### Hash Maps
- Collisions - when two numbers return the same index after mod post hashing
- Separate Chaining - Make a linked list, that stores all the values that happen to collide, on that hash code
- Size of the input, size of the storage
- The length of the hash map doesn't matter, yet the length of the input does
- Size of Input O(n)
- Size of Storage O(1)

## To build a hash map
- Array
- Hash Function
- Collision Detection
## To use a hash map
- get method (key) --> value returned
- put method (key, value)


