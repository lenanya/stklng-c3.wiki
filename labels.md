## useage
labels are like functions in other languages
they mark blocks of code that can be executed and jumped between

the most important block is main, as it marks the entry to the program

labels are followed by a : and you can `call` or `callcon` them, to jump to them.

a program must always have a `main` block, where in the program it is located however doesn't matter

#### example

```stk
block_before_main:
    push "No problem!";
    print;

main:
    push "Hello, World!";
    print;
    call otherblock;

otherblock:
    call block_before_main;
```
