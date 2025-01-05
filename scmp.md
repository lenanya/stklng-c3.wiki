### useage 
```
scmp <cmpType>;
```
compare the top 2 float nodes with a comparison type: eq | ne

#### example
```stk
push "Hi";
push "hi";
icmp eq;
// will push a boolean node with value false
```