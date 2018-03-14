As the initial step, TL0 supports the minimum needed for a working compiler:

1. only generate C code
1. only one input and output file
1. happy-flow - no compile error checking - assume legal syntax
1. no error checking
1. compiler has no state - each line holds all the information on how to generate C code from it
1. the main function expects to receive exactly 2 arguments
1. supported types:
  * `Bool`
  * `Char`
  * `Int`, with no range
  * `String`, with no range, initialized with static range. Supporting constant string (`"I am a constant string"`).
1. only stack variables - no global or dynamic, defined with `var [Type] (optional expression)`, `owner` is parsed as `var`
1. support `if (expression)`, `else`, `do` and `while (expression)`
1. `for [var-name] in (expression)` will break if `[var-name]` is equal to `(expression)`, else incrementing `[var-name]`
1. not supporting `switch` and `case`
1. support functions, `out` parameters are generated as pointers, any other access type is ignored (but must exists)
1. only supports full line comments (`# I am a full line comment`)
1. each blocks must end with one non-indented empty line
1. not supporting comment
1. no OOP or structs
1. only basic file IO support using native C function API implemented in `tl0-file.cc`
1. only basic string support using native C function API implemented in `tl0-string.cc`
1. names and expression are copied to the generated C file as-is, except replacing any `-` character with `_`
1. basic assignment support: `var-name := (expression)`, assignment to a pointed variable is done by `out var-name := (expression)`
1. `native type [name]` is generated as `typedef void* [name]`
1. `native func ...` is generated as a function declaration
1. `#include "tl0-c-api.h"` is generated