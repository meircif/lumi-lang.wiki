In order to compile Lumi code the Lumi compiler must first be compiled using a C compiler.  
The Lumi compiler can then be used to generate C code from the Lumi code.

_In all shell examples below `$CC` assumed to hold the C compiler._

# Latest Version - TL3
```sh
# compiling the TL3 compiler
$CC TL3/tl3-compiler.c TL2/lumi.2.c -ITL2 -o tl3-compiler

# compiling hello.3.lm to hello.c
tl3-compiler hello.3.lm

# compiling the C code as an executable
$CC hello.c TL3/lumi.3.c -I. -ITL3 -o hello
```
## lumi - compiling Lumi and C executable in one command
The `lumi` command compiles an executable directly from Lumi code, by running Lumi compiler and C compiler one after another.

To build `lumi`, run:
```sh
$CC lumi.c TL3/lumi.3.c -I. -ITL3 -o lumi
```

From now on, `lumi` can be used:
```sh
# Compiles "hello" executable in one command
lumi hello.3.lm
```

Notes:
* `lumi` uses the `CC` environment variable to determine the C compiler, using `gcc` if not exists
* `lumi` assumes the TL compiler is already compiled and is in `PATH`
* `lumi` supports all TL version from TL0 to TL3

# Old Versions
## TL2
```sh
# compiling the TL2 compiler
$CC TL2/tl2-compiler.c TL1/lumi.1.c -ITL1 -o tl2-compiler

# compiling hello.2.lm to hello.c
tl2-compiler hello.2.lm

# compiling the C code as an executable
$CC hello.c TL2/lumi.2.c -ITL2 -o hello
```

## TL1
```sh
# compiling the TL1 compiler
$CC TL1/tl1-compiler.c TL0/tl0-file.c TL0/tl0-string.c -ITL0 -o tl1-compiler

# compiling hello.1.lm to hello.c
tl1-compiler hello.1.lm hello.c

# compiling the C code as an executable
$CC hello.c TL1/lumi.1.c -ITL1 -o hello
```

## TL0
```sh
# compiling the TL0 compiler
$CC TL0/tl0-compiler.c TL0/tl0-file.c TL0/tl0-string.c -o tl0-compiler

# compiling hello.0.lm to hello.c
tl0-compiler hello.0.lm hello.c

# compiling the C code as an executable
$CC hello.c TL0/tl0-file.c TL0/tl0-string.c -ITL0 -o hello
```