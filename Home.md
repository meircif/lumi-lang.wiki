# Lumi Programming Language Development Wiki
Welcome to the **lumi-lang** repository Wiki!

This repository is for developing the Lumi language syntax and compilers.

## The Lumi Language
"Lumi" was chosen because:
* "Lumi" is an abbreviation for "Illuminating", which is clearly a good thing. (and the meaning of my name "Meir" in Hebrew)
* "Lumi" means "snow" in Finnish, which is bright, light, handy, flexible, strong and fun. (and I like snow)
* "Lumi" is short and fun to say.

Lumi files use `.lm` extension.

See [[Lumi Language Goals and Features]] and [[Lumi Syntax]] to understand Lumi language.

## How can I help?
Chose your difficulty:
### easy
Review this Wiki and notify me on any problem, question or suggestion you have about the concepts or the syntax of the language.
### medium
Add a standard library using the latest [[Temporary Lumi 4 (TL4) Syntax|Lumi-Syntax]].
### hard
Review or add features to the future [[Temporary Lumi 5 (TL5) compiler|TL5-features]].

## Compiler developing process
Lumi language compiler developing is done in an iterative style, where in each step a compiler is written to a temporary Lumi language - "TL" - which is a partial (or different) syntax of the final Lumi language.

These temporary Lumi languages are marked as "TL[number]" where "number is the iteration step number. "TL0" is the initial compiler temporary Lumi language, the next iteration will be TL1 and so on...
Files written in a temporary Lumi languages TL[n] should have a prefix of `.[n].lm`.

Each compiler will be written in a temporary Lumi language and will be compiled into C. Note that each compiler can be written in TL[n] but compile TL[m] code, where "m" can be different that "n". For example - `tl2-compiler.1.lm` is a code file written in TL1 that implements a compiler for TL2.

The iteration will roughly be:

1. Write TL0 compiler with C
1. Write TL0 compiler with TL0, and compile it to C using the C TL0 compiler
1. Write TL1 compiler with TL0, and compile it to C with the the TL0 compiler
1. Write TL2 compiler with TL1, and so on...

### Temporary Lumi languages features
1. [[TL0 Features]]
1. [[TL1 Features]]
1. [[TL2 Features]]
1. [[TL3 Features]]
1. [[TL4 Features]]
1. [[TL5 Features]]

## Using Lumi
See [[Compiling Lumi Code]] to learn how to compile the Lumi compiler and use it to compile Lumi code.