### useage 
```
prstk;
```
prints a formatted representation of the stack


#### example
```stk
push 69;
push "hi";
push true;
push 3.14;
prstk;
// output
// ----     Stack    ----
// 0 Int: 69
// 1 String: "hi"
// 2 Boolean: true
// 3 Float: 3.140000
// ---- End of Stack ----
```