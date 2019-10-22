This is pseudo code for Linked Lists

```js	
ALGORTIHM Includes (value)
		// INPUT <-- integer value
		// OUTPUT <-- boolean
			
			Current <-- Head

			WHILE Current is not NULL
				IF Current.Value is equal to value
					return TRUE

				Current <-- Current.Next

			return FALSE
```
Linked lists refer to a method of traversing node modules. You use the .next method typically with a while loop. A linked list is a data structure that contains nodes that links/points to the next node in the list.

There are two types of linked lists. Singly lists and Doubly lists.The title refers to how many references the list has. The singly list has one reference that points to the next node module. The doubly list refers to a list with two points of reference, one pointing to the next module and one to the previous.

## Linked Lists are Similar to Arrays, and are made up of stuff called nodes.
### Nodes - Values, Next

List - Head (Type of Node)
Node.value = some value
Node.next = a different node, with a value and a next

## Challenges for DA #1 -
Defining Linked Lists -head: {node}
Defining Node -value{any} next{node}
Defining Linked List Traverse()

```js
class Node{
      constructor(value) {
          this.value = value;
          this.next = null;
              }
         }
```
```js
class LinkedList {
   constructor() {
      this.head = null;
      }
     // traversing a linked list
     traverse() {
       let current = this.head;
       while(current.next){
        console.log(current.value)
        current = current.next;
       }
    }

const node1 = new Node(1);
const ll = new LinkedList();

ll.head = Node1;
ll.head.next = new Node(2);
```



