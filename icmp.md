### useage 
```
icmp <cmpType>;
```
compare the top 2 integer nodes with a comparison type: eq | ne | lt | le | gt | ge


#### example
```stk
push 69;
push 32;
icmp lt;
// will push a boolean node with value true
```