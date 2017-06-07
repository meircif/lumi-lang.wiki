# MR Language Development WIKI 
Welcome to the mr-dev wiki!

This repository is for developing the MR language syntax and compilers.

<img src="https://image.freepik.com/free-vector/christmas-background-with-burst-of-snowflakes_1048-4336.jpg" width="256">

## The MR Language

"MR" name was chosen because `.mr` extension was unused and it's sounds like a nickname some of my friend call me (Meir -> MR).

**The final name of the language will probably be Lumi/Lumy/Lume.**


See [[MR Language Goals and Features]] and [[MR Syntax]] to understand MR language.

## Compiler developing process

Mr language compiler developing is done in an iterative style, where in each step a compiler is written to a temporary MR language which is a partial (or different) syntax of the final MR language.

These temporary MR languages are marked as "MR[number]" where "number is the iteration step number. "MR0" is the initial compiler temporary MR language, the next iteration will be MR1 and so on...
Files written in a temporary MR languages Mr[n] should have a prefix of `.[n].mr`.

Each compiler will be written in a temporary MR language and will be compiled into C. Note that each compiler can be written in MR[n] but compile Mr[m] code, where "m" can be different that "n". For example - `mr2-compiler.1.mr` is a code file written om MR1 that implements a compiler for MR2.

The iteration will roughly be:

1. Write MR0 compiler with C
1. Write MR0 compiler with MR0, and compile it to C using the C MR0 compiler
1. Write MR1 compiler with MR0, and compile it to C with the the MR0 compiler
1. Write MR2 compiler with MR1, and so on...

### Temporary MR languages features
1. [[MR0 Features]]
1. [[MR1 Features]]
1. [[MR2 Features]]
1. [[MR3 Features]]
1. [[MR4 Features]]

***

_Image <a href="http://www.freepik.com">Designed by kjpargeter / Freepik</a>_