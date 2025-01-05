### useage 
```
ldy;
```
loads the node at the top of the stack into the Y register and pops it from the stack


#### example
```stk
push 34;
ldy;
// Y now holds 34 and the stack is empty
```