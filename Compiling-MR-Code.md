In order to compile MR code the MR compiler must first be compiled using a C compiler.  
The MR compiler can then be used to generate C code from the MR code.

_In all shell examples below `$CC` assumed to hold the C compiler._

# Latest Version - MR3
```sh
# compiling the MR3 compiler
$CC MR3/mr3-compiler.c MR2/mr.2.c -IMR2 -o mr3-compiler

# compiling hello.3.mr to hello.c
mr3-compiler hello.3.mr

# compiling the C code as an executable
$CC hello.c MR3/mr.3.c -I. -IMR3 -o hello
```
## mrb - compiling MR and C executable in one command
The `mrb` command compiles an executable directly from MR code, by running MR compiler and C compiler one after another.

To build `mrb`, run:
```sh
$CC mrb.c MR3/mr.3.c -I. -IMR3 -o mrb
```

From now on, `mrb` can be used:
```sh
# Compiles "hello" executable in one command
mrb hello.3.mr
```

Notes:
* `mrb` uses the `CC` environment variable to determine the C compiler, using `gcc` if not exists
* `mrb` assumes the MR compiler is already compiled and is in `PATH`
* `mrb` supports all MR version from MR0 to MR3

# Old Versions
## MR2
```sh
# compiling the MR2 compiler
$CC MR2/mr2-compiler.c MR1/mr.1.c -IMR1 -o mr2-compiler

# compiling hello.2.mr to hello.c
mr2-compiler hello.2.mr

# compiling the C code as an executable
$CC hello.c MR2/mr.2.c -IMR2 -o hello
```

## MR1
```sh
# compiling the MR1 compiler
$CC MR1/mr1-compiler.c MR0/mr0-file.c MR0/mr0-string.c -IMR0 -o mr1-compiler

# compiling hello.1.mr to hello.c
mr1-compiler hello.1.mr hello.c

# compiling the C code as an executable
$CC hello.c MR1/mr.1.c -IMR1 -o hello
```

## MR0
```sh
# compiling the MR0 compiler
$CC MR0/mr0-compiler.c MR0/mr0-file.c MR0/mr0-string.c -o mr0-compiler

# compiling hello.0.mr to hello.c
mr0-compiler hello.0.mr hello.c

# compiling the C code as an executable
$CC hello.c MR0/mr0-file.c MR0/mr0-string.c -IMR0 -o hello
```