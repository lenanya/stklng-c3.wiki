### useage 
```
ldxnp;
```
loads the node at the top of the stack into the X register


#### example
```stk
push 34;
ldxnp;
// X now holds 34 but the stack still has an integer node with value 34
```