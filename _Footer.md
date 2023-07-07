### This is a brainfuck JIT interpreter

I created this project after I've created [fastbf](https://pypi.org/project/fast-brainfuck/).
That project as a major problem - It takes several seconds for the C++ compiler to compile.
So I created this project, it uses llvmlite, and takes much less time to compile the code.
