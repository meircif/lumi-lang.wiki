In order to compile Lumi code the Lumi compiler must first be compiled using a C compiler.  
The Lumi compiler can then be used to generate C code from the Lumi code.

_In all shell examples below `$CC` assumed to hold the C compiler._

# Latest Version - TL4
```sh
# compiling the TL4 compiler
$CC TL4/tl4-compiler.c TL3/lumi.3.c -ITL3 -ITL4 -I. -o tl4-compiler

# compiling hello.4.lm to hello.c
tl4-compiler hello.c hello.4.lm

# compiling the C code as an executable
$CC hello.c TL4/lumi.4.c -ITL4 -o hello

# compiling C code that tests `hello-module` module
tl4-compiler -t hello-module hello-test.c hello.4.lm hello-test.4.lm
```
## "lumi" command - compiling Lumi and C in one command
The `lumi` command compiles an executable directly from Lumi code, by running Lumi compiler and C compiler one after another.

To build `lumi`, run:
```sh
$CC lumi.c TL4/lumi.4.c -ITL3 -o lumi
```

From now on, `lumi` can be used:
```sh
# Compiles "hello.c" and "hello" executable in one command
lumi hello.4.lm
```
Run `lumi -h` for help.

### LUMIPATH
For C linking purposes `lumi` command needs to know the `lumi-lang` repository path. This can be given by one of:
1. running `lumi` command inside the repository root directory
1. configuring it with `LUMIPATH` environment variable
1. running `lumi` with flag `-p <path>` (this will override `LUMIPATH` environment variable)

### Notes
* `lumi` uses the `CC` environment variable to determine the C compiler, using `gcc` if not exists
* `lumi` assumes the TL compiler is already compiled and is in `PATH`
* `lumi` supports all TL version from TL0 to TL4

# Old Versions
## TL3
```sh
# compiling the TL3 compiler
$CC TL3/tl3-compiler.c TL2/lumi.2.c -ITL2 -o tl3-compiler

# compiling hello.3.lm to hello.c
tl3-compiler hello.3.lm

# compiling the C code as an executable
$CC hello.c TL3/lumi.3.c -I. -ITL3 -o hello
```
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