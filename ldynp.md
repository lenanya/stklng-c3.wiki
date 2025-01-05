### useage 
```
ldynp;
```
loads the node at the top of the stack into the Y register


#### example
```stk
push 34;
ldynp;
// Y now holds 34 but the stack still has an integer node with value 34
```