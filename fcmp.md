### useage 
```
fcmp <cmpType>;
```
compare the top 2 float nodes with a comparison type: eq | ne | lt | le | gt | ge


#### example
```stk
push 6.9;
push 3.2;
icmp lt;
// will push a boolean node with value true
```