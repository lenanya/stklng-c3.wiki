### useage 
```
chkerr;
```
if the node at the top of the stack is an error, exits and prints the error, otherwise does nothing


#### example
```stk
push "filethatdoesntexist.txt";
ldx;
rdf;
chkerr;
// will exit and print the FileNotFound Error
```