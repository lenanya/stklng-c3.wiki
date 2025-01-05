### useage 
```
call <label>;
```
execute a different block


#### example
```stk
main:
    call otherblock;

otherblock:
    push "hi";
    print;

// this will print hi
```