# MR Language Development Wiki
Welcome to the mr-dev repository Wiki!

This repository is for developing the MR language syntax and compilers.

## The MR Language
"MR" is a temprary name that was chosen because `.mr` extension was unused and it's an abbreviation for my name (Meir -> MR).

The final name of the language will probably be "**Lumi**", with `.lm` extension. It was chosen because:
* "Lumi" is an abbreviation for "Illuminating", which is clearly a good thing. (and the meaning of my name "Meir" in Hebrew)
* "Lumi" means "snow" in Finnish, which is bright, light, handy, flexible, strong and fun. (and I like snow)
* "Lumi" is short and fun to say.

The name change will probably happen on first "fully working" compiler release.

See [[MR Language Goals and Features]] and [[MR Syntax]] to understand MR language.

## How can I help?
Currently the best way to help is review this Wiki and notify me on any problem, question or suggestion you have about the concepts or the syntax of the language.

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

## Using MR
See [[Compiling MR Code|Compiling-MR-code]] to learn how to compile the MR compiler and use it to compile MR code.