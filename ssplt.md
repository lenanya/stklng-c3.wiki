### useage 
```
ssplt;
```
splits the string node at the top of the stack at the needle supplied in X


#### example
```stk
push " ";
ldx;
push "Hello World";
ssplt;
// the stack now contains "Hello" and "World" as 2 new nodes
```