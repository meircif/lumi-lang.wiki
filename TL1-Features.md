Adding features that will make it easier to write more complex compilers:

1. better references: `user` and `owner` are generated as pointers, `var String` now initialize a pointer to `String`
1. basic classes: with only instance members
1. better expression conversion to C: `=` to `==`, `:=` to `=` and `.` to `->`, `-` can be used instead of `minus`
1. arrays support, get item by `[] Type var := arr[index]`
1. update function declaration and call to `func name([params]): [out params]`
1. functions can be called directly after `if`, `while` and `:=`, and will evaluate to the last output value
  * `[if/while] func-name([params]): [out params] ...`
  * `[var] := func-name([params]): [out params] ...`
1. comments are copied to C
1. #include `lumi.1.h` is generated
1. all external C code is now in `lumi.1.c`
1. support for variable `argv` input parameter
1. basic error handling: `raise` will start an error that will terminate the program while writing to `stderr` the function call trace (in the generate C code)
1. adding support for system functios: `exit`, `system` and `getenv`
1. variables and references are initialized with `(value)` (instead of ` := value`)
1. support string splitting with `user String ref(some-string[start:length])` + added more string functions
1. support array splitting with `user Array{Type} ref(some-array[start:length])`
1. support function references with the `Func` type
1. for loops are now global and cannot be under `do` loops:
```
for n in [value]
  # do stuff with n
```