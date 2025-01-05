### useage 
```
callcon <label>;
```
execute a different block


#### example
```stk
main:
    push true;
    callcon otherblock;

otherblock:
    push "hi";
    print;
    push false;
    callcon main;

// this will print hi but not return to main
```