### useage 
```
atf;
```
append the string node at the top of the stack into the file at the file path in X


#### example
```stk
push "hi";
push "hi.txt"
ldx;
atf;
// appends hi to hi.txt
```