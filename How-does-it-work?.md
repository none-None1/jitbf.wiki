### How does it work?

This package first translates brainfuck to LLVM IR code, then use llvmlite to compile it, llvmlite will return a function address, which is executed using ctypes.

If you still don't understand, the diagram below may help

![](https://i.postimg.cc/T3vs9HFq/diagram.png)
