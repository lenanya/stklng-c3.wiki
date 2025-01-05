### useage 
```
stx;
```
pushes the value from the X register onto the stack


#### example
```stk
push 34;
ldx;
...
stx;
// the top of the stack is now a node with value 34 which was stored in X
```