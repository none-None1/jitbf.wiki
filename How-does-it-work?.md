### How does it work?

This package first translates brainfuck to LLVM IR code, then use llvmlite to compile it, llvmlite will return a function address, which is executed using ctypes.
